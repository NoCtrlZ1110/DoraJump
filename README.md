# DoraJump

Game platformer leo thang theo chiều dọc lấy cảm hứng từ tựa game **Doodle Jump**, được phát triển bởi **Team NoCtrlZ1110** bằng C++ và SDL2.

## Giới thiệu

Trong DoraJump, người chơi điều khiển nhân vật nhảy lên các nền tảng (platform) liên tiếp để leo càng cao càng tốt. Điểm số tăng dần theo độ cao đạt được. Trò chơi kết thúc khi nhân vật rơi xuống khỏi màn hình.

## Tính năng

- **Hai loại platform:**
  - Platform xanh (thật): đứng được bình thường
  - Platform nâu (giả): sẽ sụp xuống khi nhân vật đặt chân lên
- **Power-up:** Rocket giúp nhân vật bay vọt lên cao
- **Kẻ thù:** Chuột (Mouse) xuất hiện cản đường
- **Hệ thống vật lý:** Trọng lực, vận tốc, cuộn màn hình theo nhân vật
- **Độ khó tăng dần:** Số lượng platform giảm theo điểm số
- **Hiệu ứng âm thanh và nhạc nền**
- **Animation nhân vật và UI**

## Yêu cầu hệ thống

- Windows (đã bao gồm file `.exe` và đầy đủ DLL)
- Hoặc build từ source với Code::Blocks + MinGW + SDL2

## Cách chơi

| Phím | Hành động |
|------|-----------|
| Mũi tên Trái / Phải | Di chuyển nhân vật |
| Mũi tên Xuống | Nạp lực nhảy cao hơn |
| Phím bất kỳ | Bắt đầu game (từ màn hình menu) |
| Space | Chơi lại (sau khi game over) |

## Build và chạy

### Chạy trực tiếp (Windows)

```
DoraJump.exe
```

Tất cả file DLL cần thiết đã có sẵn trong thư mục gốc.

### Build từ source

1. Cài đặt [Code::Blocks](http://www.codeblocks.org/) + MinGW
2. Mở file `DoraJump.cbp`
3. Chọn **Build → Build and Run** (hoặc nhấn F9)

**Thư viện cần thiết:**
- SDL2 2.0.8
- SDL2_image 2.0.3
- SDL2_mixer 2.0.2
- SDL2_ttf 2.0.14

(Tất cả đã có sẵn trong thư mục `LibSdl2/`)

## Cấu trúc dự án

```
DoraJump/
├── main.cpp              # Vòng lặp game chính
├── MainObject.*          # Nhân vật người chơi
├── BaseObject.*          # Lớp cơ sở render
├── Platform.*            # Platform (thật/giả)
├── PowerUp.*             # Vật phẩm power-up
├── ThreatObjects.*       # Kẻ thù
├── Score.*               # Hiển thị điểm số
├── ImpTimer.*            # Điều khiển FPS
├── CommonFunction.*      # Hằng số và kiểu dùng chung
├── img/                  # Tài nguyên hình ảnh
├── Sound/                # Tài nguyên âm thanh
├── LibSdl2/              # Thư viện SDL2
└── DoraJump.exe          # File thực thi (đã build)
```

## Thông số kỹ thuật

| Thông số | Giá trị |
|----------|---------|
| Độ phân giải | 450 × 650 px |
| FPS mục tiêu | 65 |
| Tốc độ nhảy | 17 |
| Số platform | 15 (giảm dần theo điểm) |

## Nhóm phát triển

**Team NoCtrlZ1110**

---

*Dự án môn học — lấy cảm hứng từ [Doodle Jump](https://en.wikipedia.org/wiki/Doodle_Jump)*
