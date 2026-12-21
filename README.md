# Tử Vi Đẩu Số

Công cụ an lá số và tra cứu Tử Vi Đẩu Số (紫微斗數) theo Tam Hợp phái, kèm Phi Tinh Tứ Hóa, đại hạn, lưu niên, cách cục và nguyên văn 《紫微斗數全書》.

Phần mềm được viết bởi **Dương Tam Trường Đạo Trưởng**.

- Dùng trực tiếp trên trình duyệt, không cần cài đặt, không cần tài khoản.
- Lá số và sự kiện người dùng nhập chỉ lưu trên máy của người dùng, không gửi đi đâu.
- Lõi an sao: thư viện iztro 2.6.5 (giấy phép MIT).
- Bảng an Khôi Việt theo các phái và bảng miếu hãm phụ tinh (全書派) tham khảo từ Renhuai123/ziwei-doushu (giấy phép MIT, © 2026 紫微研究).
- Bảng miếu hãm sách Việt lấy từ doanguyen/lasotuvi (giấy phép MIT).

## Bật phần "Hỏi đáp lá số"

Phần hỏi đáp gồm khung chat trong `index.html` và máy chủ trung gian `api/hoi-dap.js`. Máy chủ giữ khóa API của Anthropic; khóa không bao giờ xuống trình duyệt. Khi chưa có máy chủ, khung chat tự ẩn.

1. Vào vercel.com, đăng nhập bằng GitHub, chọn **Add New → Project**, chọn repo `tuvi`, giữ cấu hình mặc định (Framework: Other), bấm **Deploy**.
2. Trong project vừa tạo: **Settings → Environment Variables**, thêm:
   - `ANTHROPIC_API_KEY`: khóa lấy ở console.anthropic.com (nên đặt hạn mức chi tiêu tháng ở đó).
   - `MODEL` (tùy chọn): mặc định `claude-sonnet-5-5`; muốn rẻ hơn dùng `claude-haiku-5-5`.
   - `ALLOWED_ORIGINS` (tùy chọn): mặc định `https://duongtamtruong08.github.io`.
3. Deploy lại. Trang trên Vercel (`https://<tên>.vercel.app`) dùng được ngay.
4. Muốn bật cả trên GitHub Pages: điền `AI_ENDPOINT='https://<tên>.vercel.app/api/hoi-dap'` trong `index.html` (tìm `const AI_ENDPOINT=''`).

Dữ liệu cá nhân (Luật BVDLCN, NĐ 356/2025): người dùng phải tích ô đồng ý trước khi hỏi; trang gửi ngày giờ sinh, giới tính, lá số và câu hỏi, không gửi họ tên; máy chủ không ghi log nội dung; lịch sử hỏi đáp chỉ nằm trong trình duyệt và mất khi tải lại trang. Dữ liệu được Anthropic (Hoa Kỳ) xử lý để tạo câu trả lời. Khung chat ghi rõ là trợ lý AI và câu trả lời do AI tạo (Luật Trí tuệ nhân tạo 134/2025/QH15, hiệu lực 01/3/2026).
