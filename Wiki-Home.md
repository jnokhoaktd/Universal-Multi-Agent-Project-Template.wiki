
📚 Universal Multi-Agent Project Template — Wiki Home
Tác giả / Nhà sáng lập: Trần Đăng Khoa (karlson)

Lĩnh vực áp dụng: AI/ML, Khoa học dữ liệu, Tài chính định lượng (Quantitative Finance), Web/SaaS & Nghiên cứu khoa học.

🌟 Chào mừng đến với Wiki dự án!
Kho lưu trữ này cung cấp bộ khung mã nguồn tiêu chuẩn quốc tế giúp các cá nhân hoặc nhóm làm việc phối hợp trơn tru cùng lúc với nhiều AI Agent khác nhau (như Claude Code, Cursor, GitHub Copilot, Gemini, Antigravity) mà không lo xung đột mã nguồn (merge conflict) hay đứt gãy ngữ cảnh (context loss).

🏛️ Các Nguyên Tắc Vận Hành Cốt Lõi
Hợp đồng dữ liệu tuyệt đối (shared_interfaces/contracts.py): Mọi module giao tiếp qua Pydantic v2 để đảm bảo an toàn kiểu dữ liệu tại thời điểm chạy (runtime).

Phân tách mô-đun độc lập (src/module_1 đến src/module_5): Cho phép các thành viên và AI phát triển độc lập trên máy cá nhân.

Đồng bộ trí nhớ AI (.ai-context/ & HANDOFF.md): Duy trì liên tục nhật ký quyết định và trạng thái sprint giữa các phiên làm việc.

🤝 Contributing Guidelines — Hướng dẫn đóng góp mã nguồn
Chào mừng bạn đến với cộng đồng phát triển Universal Multi-Agent Project Template! Tài liệu này quy định các tiêu chuẩn kỹ thuật, quy trình phối hợp giữa các thành viên và các AI Agent nhằm đảm bảo dự án luôn mượt mà, không xảy ra xung đột (merge conflict) và tuân thủ chặt chẽ kiến trúc mô-đun.

1. Nguyên Tắc Cốt Lõi Khi Đóng Góp
Bất di bất dịch với Pydantic Contracts: Mọi dữ liệu truyền giữa các module phải thông qua shared_interfaces/contracts.py. Tuyệt đối không tự ý thay đổi cấu trúc schema nếu chưa có sự đồng thuận của nhóm.

Độc lập mô-đun (Modular Isolation): Bạn chỉ chỉnh sửa mã nguồn bên trong module được phân công (ví dụ: src/module_3_core_engine/). Không import trực tiếp chéo giữa các module mà không qua contract chung.

Đồng bộ trí nhớ AI: Trước và sau mỗi phiên làm việc với AI Agent (Claude, Cursor, Copilot, Gemini), hãy cập nhật tệp .ai-context/DECISION_LOG.md và HANDOFF.md.

2. Quy Trình Git & Branching Strategy
Dự án áp dụng mô hình Git Flow thu gọn để quản lý mã nguồn song song:

Tạo GitHub Issue & Gắn Task:

Mọi công việc (tính năng mới, sửa lỗi) bắt đầu từ một GitHub Issue và được kéo vào GitHub Projects Board.

Gắn nhãn phân loại (ví dụ: module-3, bug, enhancement).

Tạo nhánh làm việc (Feature Branch):

Đặt tên nhánh theo cú pháp: feature/module-X-ten-tinh-nang hoặc fix/mo-ta-loi.

Lệnh tạo nhánh từ main mới nhất:

Bash
git checkout main
git pull origin main
git checkout -b feature/module-3-deep-quant-model
Commit chuẩn chỉnh:

Sử dụng tiền tố Conventional Commits: feat:, fix:, docs:, refactor:, chore:.

Ví dụ: git commit -m "feat(module-3): implement Pydantic validation for model inference output"

Tạo Pull Request (PR):

Đẩy nhánh lên GitHub và tạo Pull Request trỏ vào nhánh main.

Liên kết PR với GitHub Issue tương ứng (ví dụ: Closes #15).

3. Tiêu Chuẩn Viết Code & Kiểm Thử (Coding Standards & Pytest)
Python Type Hints: Tất cả các hàm và phương thức bắt buộc phải có khai báo kiểu dữ liệu rõ ràng (typing).

Docstrings: Viết mô tả ngắn gọn cho các class và hàm cốt lõi theo chuẩn Google hoặc PEP 257.

Kiểm thử tự động (Unit Tests):

Mọi tính năng mới hoặc thay đổi contract phải đi kèm unit test đặt trong thư mục tests/.

Chạy kiểm thử cục bộ trước khi push code:

Bash
pytest tests/
Hệ thống GitHub Actions CI sẽ tự động chạy lại các bài kiểm thử này trên mỗi Pull Request.

4. Tương Tác Cùng Các AI Agent
Khi sử dụng các công cụ AI (như Claude Code, Cursor, Copilot, Gemini) để hỗ trợ viết code trong template này:

Hãy cung cấp tệp AGENTS.md hoặc các tệp trong thư mục .ai-context/ làm ngữ cảnh ban đầu cho AI.

Đảm bảo AI không làm lộ hoặc đẩy các thông tin nhạy cảm như .env, API Keys, file dữ liệu nặng (.csv, .parquet, .db) hay trọng số mô hình (.pt, .safetensors) lên Git nhờ vào tệp .gitignore chuẩn.