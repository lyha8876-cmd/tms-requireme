# Traceability Matrix — Dự án TMS (ICTU)

Bảng truy vết đầy đủ từ **NEED → FEAT → UC → SUPL** cho hệ thống Quản lý Đào tạo (TMS).

| Mã yêu cầu | Tầng | NEED | FEAT | UC / SUPL | Ưu tiên (MoSCoW / P) | Phân loại Kano / FURPS+ | Milestone (Phase) | Trạng thái |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **NEED-01** | NEED | NEED-01: Tự động hóa đăng ký môn học | FEAT-01, FEAT-02 | — | P0-Critical (Must-have) | — | Phase 1 — MVP | In Development |
| **NEED-02** | NEED | NEED-02: Minh bạch thông tin đào tạo | FEAT-03 | — | P1-High (Must-have) | — | Phase 2 — Enhanced | Specified |
| **NEED-03** | NEED | NEED-03: Cảnh báo học vụ sớm | FEAT-05 | — | P2-Medium (Should-have) | — | Phase 3 — Advanced | Backlog |
| **FEAT-01** | FEAT | NEED-01 | FEAT-01: Đăng ký môn học trực tuyến | UC-DK-01, UC-DK-02, UC-DK-03 | P0-Critical (Must-have) | Performance | Phase 1 — MVP | In Development |
| **FEAT-02** | FEAT | NEED-01 | FEAT-02: Xếp thời khóa biểu tự động | UC-TKB-01 | P1-High (Must-have) | Performance | Phase 1 — MVP | Specified |
| **FEAT-03** | FEAT | NEED-02 | FEAT-03: Tra cứu CTĐT & Kết quả học tập | UC-TC-01 | P1-High (Should-have) | Basic | Phase 2 — Enhanced | In Analysis |
| **UC-DK-01** | UC | NEED-01 | FEAT-01 | Sinh viên đăng ký môn học | P0-Critical (Must-have) | Functionality | Phase 1 — MVP | In Development |
| **UC-DK-02** | UC | NEED-01 | FEAT-01 | Sinh viên hủy đăng ký môn học | P1-High (Must-have) | Functionality | Phase 1 — MVP | Specified |
| **UC-DK-03** | UC | NEED-01 | FEAT-01 | Sinh viên xem lịch sử đăng ký | P2-Medium (Should-have) | Usability | Phase 2 — Enhanced | In Analysis |
| **UC-TKB-01** | UC | NEED-01 | FEAT-02 | Xếp thời khóa biểu không trùng lịch | P1-High (Must-have) | Functionality | Phase 1 — MVP | Backlog |
| **UC-TC-01** | UC | NEED-02 | FEAT-03 | Tra cứu chương trình đào tạo & tín chỉ | P2-Medium (Should-have) | Usability | Phase 2 — Enhanced | Backlog |
| **SUPL-P-01** | SUPL | NEED-01 | FEAT-01, FEAT-02 | Phản hồi <= 2s với 5.000 CCU | P0-Critical (Must-have) | FURPS-P (Performance) | Phase 1 — MVP | Specified |
| **SUPL-R-01** | SUPL | NEED-01, NEED-02 | FEAT-01, FEAT-03 | Độ sẵn sàng Uptime >= 99.9% | P1-High (Must-have) | FURPS-R (Reliability) | Phase 1 — MVP | In Analysis |
