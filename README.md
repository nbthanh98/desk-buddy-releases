# Desk Buddy

Một thú cưng nhỏ sống trên màn hình, gõ phím cùng bạn. / A small pet that lives on your desktop and types along with you.

## Tải về / Download

Tải file `.dmg` mới nhất ở mục [Releases](https://github.com/nbthanh98/desk-buddy-releases/releases/latest). Chạy trên macOS, chip Apple silicon và Intel.

Download the latest `.dmg` from [Releases](https://github.com/nbthanh98/desk-buddy-releases/releases/latest). Runs on macOS, Apple silicon and Intel.

## Cài bằng Homebrew / Install with Homebrew

```bash
brew tap nbthanh98/desk-buddy
brew trust nbthanh98/desk-buddy
brew install --cask desk-buddy
```

## Cài đặt

1. Mở file `.dmg`, kéo Desk Buddy vào thư mục Applications.
2. Mở Desk Buddy. Bản này chưa được Apple kiểm tra, nên lần đầu macOS sẽ chặn. Bấm "Xong" (Done), rồi mở Cài đặt hệ thống → Quyền riêng tư & Bảo mật, kéo xuống và bấm "Vẫn mở" (Open Anyway), nhập mật khẩu máy. Việc này chỉ cần làm một lần.
3. Cửa sổ hướng dẫn hiện ra: chọn thú cưng, rồi bấm "Mở Cài đặt" và bật công tắc Desk Buddy trong mục Theo dõi đầu vào (Input Monitoring) để thú cưng gõ phím cùng bạn.

## Install

1. Open the `.dmg` and drag Desk Buddy into Applications.
2. Open Desk Buddy. This build is not notarized by Apple yet, so macOS blocks it the first time. Click "Done", then open System Settings → Privacy & Security, scroll down, click "Open Anyway" and enter your password. You do this only once.
3. The setup window opens: pick your pet, click "Open Settings" and switch on Desk Buddy under Input Monitoring so the pet can type along with you.

## Linux (Ubuntu, Debian, x86_64)

```bash
sudo apt install ./Desk-Buddy_0.1.0_amd64.deb
```

Hoặc tải file `.AppImage`, cho phép chạy (`chmod +x`) rồi mở; bản AppImage tự cập nhật. Để thú cưng gõ phím theo mọi app, chọn phiên "Ubuntu on Xorg" ở màn hình đăng nhập (trên Wayland nó chỉ thấy phím khi cửa sổ của nó đang được chọn).

Or download the `.AppImage`, make it executable (`chmod +x`) and open it; the AppImage updates itself. For the pet to type along in every app, pick "Ubuntu on Xorg" on the login screen (on Wayland it only sees keys while its own window has focus).

## Quyền riêng tư / Privacy

Desk Buddy chỉ dùng phím bạn gõ để thú cưng cử động. Phím không bao giờ được lưu lại hay gửi đi đâu. / Desk Buddy only uses your keystrokes to animate the pet. Keys are never stored or sent anywhere.

Bản mới tự cập nhật: app sẽ báo khi có phiên bản mới. / Updates: the app tells you when a new version is out.
