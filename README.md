# YouTube Pro Home Assistant Integration 5.26.0

Custom integration **YouTube Pro 5.26.0** cho Home Assistant. Integration kết nối tới add-on **YouTube Pro 5.26.0+** đang chạy trên cổng `2032`, dùng chung playback engine, Media Browser và Integration API v4 của add-on. Integration này không dùng chung config entry, token hoặc dữ liệu với bản YouTube Music Lite.

## Yêu cầu

- Home Assistant `2026.2.0` trở lên.
- Add-on **YouTube Pro 5.26.0** trở lên (Integration API v4).
- Add-on đang chạy và đã có License Key hợp lệ.

## Cài bằng HACS

1. Mở **HACS → Integrations**.
2. Chọn menu ba chấm → **Custom repositories**.
3. Nhập URL repository GitHub này và chọn loại **Integration**.
4. Cài **YouTube Pro** rồi khởi động lại Home Assistant.
5. Vào **Settings → Devices & services → Add integration → YouTube Pro**.

## Cài thủ công

Sao chép thư mục `custom_components/youtube_pro` từ repository này vào thư mục cấu hình Home Assistant. Kết quả phải là:

```text
/config/custom_components/youtube_pro/manifest.json
```

Sau đó khởi động lại Home Assistant.

Nếu cần cài ngay, tải asset `youtube_pro-manual-v5.26.0.zip` trong release `v5.26.0`, giải nén để có `custom_components/youtube_pro`, rồi khởi động lại Home Assistant.

## Cấu hình

1. Khởi động add-on **YouTube Pro 5.26.0** trên cổng `2032`.
2. Mở add-on → **Trang chủ → Hẹn giờ → Home Assistant integration** để sao chép Integration token.
3. Trong config flow, giữ URL là `auto` (khuyến nghị). Integration tự dò endpoint qua Supervisor/DNS nội bộ; chỉ nhập URL thủ công khi mạng có cấu hình đặc biệt.
4. Dán token, chọn loa mặc định cho Media Browser và chọn **nguồn tìm kiếm** mặc định (YouTube, Zing MP3, NhacCuaTui, Radio Browser hoặc Podcast).

Sau khi cài, có thể mở **Configure** trên integration để đổi loa mặc định hoặc nguồn tìm kiếm. Integration tự reload khi lưu options.

Nếu cần URL thủ công, dùng `http://homeassistant.local:2032` hoặc IP LAN của Home Assistant.

### Nếu HACS báo `custom_components/None/manifest.json`

Xóa repository YouTube Pro khỏi **HACS → Custom repositories**, khởi động lại Home Assistant, rồi thêm lại đúng URL repository này với loại **Integration**. Không thêm URL release ZIP và không thêm thư mục con. HACS phải truy cập được cả `api.github.com` và `raw.githubusercontent.com`; lỗi `None` thường là cache cây repository cũ hoặc kết nối GitHub API bị timeout.

## Tính năng

- **Media Browser native**: khám phá, playlist, queue theo loa, lịch sử và tìm kiếm.
- **Kho nhạc mới của add-on 5.26.0**:
  - **Zing MP3**: khám phá Top 100, Nhạc mới, Zing Chart và tìm kiếm bài hát.
  - **NhacCuaTui**: khám phá bảng xếp hạng và tìm kiếm bài hát/NCT.
  - **Radio Browser**: các mục Việt Nam/quốc tế, phát đài trực tiếp qua relay của add-on.
  - **Podcast**: tìm show, mở danh sách tập và phát từng tập.
  - **YouTube**: nhạc và video như trước đây.
- **Chọn nguồn tìm kiếm**: ô Search native của Media Browser tìm theo nguồn đã chọn trong Configure; khi tìm video (`media_content_type=video`) vẫn dùng tìm kiếm video YouTube.
- **Phát URL linh hoạt**: service nhận URL YouTube, NhacCuaTui, Zing MP3, radio, podcast và MV NhacCuaTui (`media_kind: video`); mọi URL đều đi qua add-on để resolve relay/license, không gọi phát trực tiếp ra loa.
- **Nhóm nhiều loa**: service `youtube_pro.play` và `youtube_pro.play_playlist` nhận một hoặc nhiều `entity_id`; add-on tạo nhóm phát đồng bộ và tự chuyển bài cho cả nhóm.
- **Chất lượng âm thanh NCT**: sensor mới hiển thị chất lượng hiện tại (`auto`, `128`, `320`, `lossless`) và service `youtube_pro.set_quality` đổi chất lượng trong add-on. Chất lượng lossless chỉ phát khi tài khoản NCT VIP có quyền; nếu không add-on tự hạ mức phù hợp.
- **Video YouTube/MV**: giữ nguyên resolve video progressive, phụ đề, SponsorBlock và tự chuyển audio fallback cho HomePod/AirPlay hoặc thiết bị chỉ phát tiếng.
- **Xóa phiên theo loa**: service `youtube_pro.clear_session` xóa phiên cũ/stopped của đúng `media_player` mà không gửi `media_stop` (mặc định `stop_player: false`), nên không cắt nhạc Music Assistant hoặc ứng dụng khác. Add-on 5.26.0 cũng tự bỏ phiên cũ và phiên của entity không còn tồn tại.
- **Queue theo loa**: xem và thao tác đúng danh sách tiếp theo của `media_player` đang chọn.
- **Smart Radio** từ bài đang phát (theo bài gốc + lịch sử), tự bổ sung đề xuất khi danh sách gần hết.
- **Không cần đăng nhập Google** hoặc đồng bộ tài khoản YouTube. Tài khoản NCT (nếu dùng) được quản lý trong add-on, không lưu mật khẩu và không trả token về integration.
- **Sensor**: Health, Extractor, Resolve time, Active sessions, Transport, NCT audio quality.
- **Service**: `youtube_pro.play`, `youtube_pro.play_playlist`, `youtube_pro.enqueue`, `youtube_pro.start_radio`, `youtube_pro.set_timer`, `youtube_pro.set_quality`, `youtube_pro.clear_session`, `youtube_pro.pause`, `youtube_pro.resume`.
- **Diagnostics**: tải chẩn đoán config entry (token được che) tại **Settings → Devices & services → YouTube Pro → Download diagnostics**.
- **Repair issue**: tự hiện khi không kết nối được add-on hoặc token bị từ chối và tự biến mất khi kết nối lại.

Ví dụ phát nhóm nhiều loa:

```yaml
service: youtube_pro.play
data:
  entity_id:
    - media_player.kitchen
    - media_player.living_room
  url: https://www.nhaccuatui.com/song/JzDZ5BW4RSTI
  title: Nơi Này Có Anh
  media_kind: audio
```

Ví dụ đổi chất lượng NCT:

```yaml
service: youtube_pro.set_quality
data:
  quality: "320"
```

Ví dụ xóa phiên cũ của một loa mà không đụng nhạc đang phát từ Music Assistant:

```yaml
service: youtube_pro.clear_session
data:
  entity_id: media_player.loa_phong_ngu
```

## Cập nhật token

Nếu tạo token mới trong add-on, Home Assistant sẽ mở luồng re-auth để nhập token mới. Token cũ không được dùng tiếp. Integration lưu token trong config entry của Home Assistant và chỉ gửi trong header `Authorization: Bearer` tới `/api/integration/*`.

## Bản Lite

YouTube Pro dùng integration domain `youtube_pro` và cổng `2032`. Bản Lite giữ domain riêng và cổng `2232`, có thể chạy song song.

## Riêng tư và an toàn

Integration chỉ chứa mã cài đặt cần thiết. Nó không chứa PayOS secret, database secret, Worker service token, license key hoặc mật khẩu Admin. Không có token NCT hay token Integration nào được ghi ra log hoặc trả về trong diagnostics.

## English summary

YouTube Pro 5.26.0 is a Home Assistant custom integration for the YouTube Pro 5.26.0+ add-on (API v4, port 2032). It exposes YouTube, Zing MP3, NhacCuaTui, Radio Browser and Podcast catalogs in Media Browser, supports configurable Media Browser search source, group playback on multiple `media_player` entities, NCT audio quality selection via `youtube_pro.set_quality`, per-speaker session cleanup via `youtube_pro.clear_session`, six diagnostic sensors and nine services. Install via HACS as an Integration or copy `custom_components/youtube_pro` to `/config/custom_components/`.
