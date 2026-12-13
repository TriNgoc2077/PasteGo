# M36 — Cookies Instagram (D38)

File liên quan: [`src/extractor/ytdlp.rs`](../../../src/extractor/ytdlp.rs) (`CookieFiles`, `instagram_login_wall`), [`src/extractor/select.rs`](../../../src/extractor/select.rs) (`NO_MEDIA_DETAIL`), [`src/error.rs`](../../../src/error.rs) (mức log), [`src/config.rs`](../../../src/config.rs) (`INSTAGRAM_COOKIES_FILE`). Sổ tay: [deploy-render.md §7](../../ops/deploy-render.md).

## 1. Khi log im lặng

Trang báo "Không tìm thấy", nhưng log Render không có dòng nào. Lý do: lỗi 4xx được ghi bằng `tracing::debug!`, còn Render chỉ giữ `info` trở lên. Bài học: **một lỗi người dùng thấy được thì phải có dấu vết trong log**. Giờ là `tracing::warn!`. `detail` đã qua `log_safe` (giấu link và id bài), nên nâng mức log không làm lộ gì thêm.

## 2. "Thành công" mà không có gì

Instagram chặn IP Render, nhưng yt-dlp **không báo lỗi**: cờ `--ignore-no-formats-error` (cần cho bài ảnh) bảo nó cứ trả JSON dù không có video. `select` không thấy gì để tải → `NoMedia` → `NotFound`. Chạy cùng link, cùng phiên bản yt-dlp ở máy nhà thì ra 12 format. Vậy chính IP là vấn đề, không phải bài bị xoá.

Cách sửa nằm ở chỗ có đủ thông tin nhất: trong `YtDlp::extract`, biết nền tảng là Instagram. Bài Instagram nào cũng có ảnh hoặc video, nên "không có gì" ở đây nghĩa là "phải đăng nhập":

```rust
let parsed = parse(&output.stdout, url.platform(), &self.limits);
if url.platform() == Platform::Instagram {
    parsed.map_err(instagram_login_wall)
} else {
    parsed
}
```

`Result::map_err` chỉ chạm vào nhánh `Err`, nhánh `Ok` đi qua nguyên vẹn. Giống `promise.catch(e => …)` nhưng trả về giá trị chứ không ném lại.

`instagram_login_wall` so `e.detail` với hằng `select::NO_MEDIA_DETAIL` thay vì gõ lại chuỗi. Nếu ai đổi câu chữ trong `select.rs`, hai nơi vẫn khớp.

## 3. Một kiểu dữ liệu thay cho hai biến rời

Trước đây có `youtube_cookies: Option<PathBuf>` và hàm `uses_cookies(url)` chỉ trả `true` cho YouTube. Thêm Instagram mà cứ thêm biến và thêm `if` thì dễ gửi nhầm cookies YouTube cho Instagram. Giờ là một struct:

```rust
pub struct CookieFiles {
    pub youtube: Option<PathBuf>,
    pub instagram: Option<PathBuf>,
}

impl CookieFiles {
    pub fn for_url(&self, url: &NormalizedUrl) -> Option<&Path> {
        match url.platform() {
            Platform::YouTube => self.youtube.as_deref(),
            Platform::Instagram => self.instagram.as_deref(),
            _ => None,
        }
    }
}
```

- `match` buộc mình nghĩ tới mọi nền tảng. Nhánh `_ => None` nói rõ: TikTok, Facebook, X không nhận cookies nào.
- `as_deref()` biến `&Option<PathBuf>` thành `Option<&Path>`: cho mượn, không chép. Giống `Option<String>` → `Option<&str>`.
- `#[derive(Default)]` cho `CookieFiles::default()` = cả hai là `None`, dùng trong `YtDlp::new`.

## 4. Vòng lặp trên tuple ở `main.rs`

Hai khối `if let` gần như giống hệt (YouTube, Instagram) gộp thành một vòng lặp trên mảng tuple `(file, tên biến, tên nền tảng)`. `let Some(file) = file else { continue };` là **let-else**: nếu không khớp mẫu thì phải thoát khỏi khối (`continue`, `return`, `break`).
