# Hồ Huy Thuận

**Game Developer · Unity (C#) & Godot** · Sinh viên năm 3 Kỹ thuật Phần mềm, UIT (ĐHQG-HCM)

[Portfolio](https://thuanhuy2006.github.io/) · [itch.io](https://thuanhuy2006.itch.io/) · `thuanhuyho2006@gmail.com`

---

Tập trung lập trình gameplay, thiết kế màn chơi 3D và tối ưu hiệu năng cho các bản build chơi được thực tế. Hiện có 5 sản phẩm đã phát hành trên itch.io, trong đó có đồ án hợp tác **UIT x ZPS (VNG)**.

## Dự án chính

### Hải Cẩu Cưng Đụng Độ — Unity / C# · 3D Physics Arena
> Đồ án môn Phát triển Game (UIT) · Nhóm 3 người · [Chơi trên itch.io ↗](https://tdsony.itch.io/hai-cau-cung-dung-do)

Game đấu trường hành động va chạm vật lý Top-down 3D (lấy cảm hứng từ minigame cùng tên trong *Honkai: Star Rail*) — người chơi điều khiển hải cẩu lao đụng, tấn công và tung kỹ năng trong đấu trường 3D để hạ đối thủ và tích điểm.

- Trực tiếp lập trình toàn bộ hệ thống nhân vật chính (Hải cẩu): quản lý máu (HP), cơ chế lao đụng tấn công và bộ kỹ năng chiến đấu.
- Xây dựng xử lý va chạm vật lý 3D giữa các thực thể, cách tính điểm và phối hợp nhóm hoàn thiện core loop trận đấu.

### Foxy: The Last Guardian — Godot 4.7 / GDScript / Blender · UIT x ZPS (VNG)
> Nhóm 6 người · 10–12/2026 · Alpha Test · [Chơi trên itch.io ↗](https://suzukiharuto192.itch.io/group6-foxy-thelastguardian)

Game Top-down 3D khám phá và đánh quái. Đóng góp **199 commits** (nhiều nhất nhóm), kết hợp **Claude Code** và **Antigravity** để tăng tốc phát triển và tự kiểm chứng qua E2E autotest.

- **Map Sa Mạc (Map 2) & Map Núi (Map 4):** Viết tool procedural builder bằng GDScript, dựng object 3D qua Blender, cắt thấp vách nam cho góc nhìn top-down và chống lỗi nhảy tắt / kẹt map.
- **Tối ưu hiệu năng & Shader:** Loại bỏ **56%** lưới địa hình, cây đá ngoài tầm camera kết hợp rút tầm đổ bóng, giảm **~4,5×** số tam giác mỗi khung hình; viết shader lửa và ánh sáng giả.
- **Chế độ Vô tận (tự đề xuất):** Tự viết GDD lấy cảm hứng từ *HSR Currency Wars* & *TFT*; triển khai `EndlessRunManager` (20 trang bị, 16 Lõi Công Nghệ, 6 Echo), `EndlessBossBridge`, UI cửa hàng, cân bằng chỉ số, E2E autotest và thu thập đánh giá Alpha Test qua Google Forms.

## Các prototype Unity khác

| Prototype | Mô tả | Công nghệ | Link |
|---|---|---|---|
| **2D Platformer** | Cơ chế di chuyển, nhảy, xử lý va chạm mặt đất và vượt chướng ngại vật 2D | Unity · C# | [itch.io ↗](https://thuanhuy2006.itch.io/2d-platformer) |
| **2D Shooter** | Điều khiển bắn đạn, phát hiện va chạm 2D và quản lý vòng đời enemy | Unity · C# | [itch.io ↗](https://thuanhuy2006.itch.io/2d-shooter) |
| **Roll-a-ball** | Prototype 3D làm quen Rigidbody, vật lý lăn bóng, thu thập vật phẩm và tính điểm | Unity · C# | [itch.io ↗](https://thuanhuy2006.itch.io/roll-a-ball) |

## Kỹ thuật & Công cụ

| Nhóm | Công cụ / Kỹ năng |
|---|---|
| **Game Engines** | Unity, Godot 4.7 |
| **Ngôn ngữ** | C#, GDScript, SQL (cơ bản) |
| **AI & 3D Tools** | Claude Code, Antigravity, Blender, Git / GitHub |
| **Thiết kế & Kiểm thử** | GDD / Game Design, 3D Level Design, Tối ưu hiệu năng 3D, E2E Autotest, Alpha Test (Google Forms) |
