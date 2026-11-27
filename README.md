# Networking in Flutter: Flutter Apprentice, Chương 12

Báo cáo eLearning môn **Lập trình thiết bị di động**: trình bày Chương 12 *Networking in Flutter* (sách **Flutter Apprentice**, ấn bản 4, Kodeco) và demo app **Recipe Finder** lấy công thức nấu ăn thật từ **Spoonacular API** bằng thư viện **Chopper**.

| | |
| --- | --- |
| **Đề tài** | Networking in Flutter (Flutter Apprentice, Chương 12) |
| **Sinh viên** | Cao Lê Huy Hoàng |
| **MSSV** | 077206010722 |
| **Môn học** | Lập trình thiết bị di động |
| **GitHub** | <https://github.com/hoangclh0722-netizen/Networking-in-Flutter-Chuong12> |

## Cấu trúc repo

```
├── slides/        Slide báo cáo (.pptx)
├── code/          Source code app Recipe Finder (Flutter, chạy trên Chrome)
└── screenshots/   Ảnh app đang chạy
```

## Nội dung chính

- **REST API:** app gửi request (method + URL + query), server trả response (status code + JSON).
- **Cách 1, package `http`:** `http.get(Uri.parse(url))`, kiểm tra `statusCode`, `json.decode` rồi `fromJson` thành model.
- **Cách 2, Chopper:** khai báo API bằng `@Get`, `@Query`, `@Path`; `build_runner` sinh code; **Interceptor** tự gắn `apiKey` và ghi log; **Converter** đổi JSON thành `Recipe`; kết quả gói trong `Result` (`Success` / `Error`).

## Chạy app

Yêu cầu: **Flutter** (đã chạy trên 3.47) và **Chrome**. API key đã có sẵn trong code nên chạy được ngay:

```
git clone https://github.com/hoangclh0722-netizen/Networking-in-Flutter-Chuong12.git
cd Networking-in-Flutter-Chuong12/code
flutter pub get
flutter run -d chrome
```

Key miễn phí chỉ có 50 điểm/ngày (reset 7h sáng giờ VN). Nếu hết lượt, đăng ký key khác tại <https://spoonacular.com/food-api> rồi chạy `flutter run -d chrome --dart-define=SPOONACULAR_API_KEY=<key>`.

Gõ `pasta` để tìm, bấm nút **Salad / Dessert…** để lọc theo loại, bấm một món để xem chi tiết. Log request/response hiện trong Terminal.

## Phần em chỉnh sửa và mở rộng

Code gốc viết cho Flutter 3.16; em sửa để chạy trên Flutter 3.47 và thêm tính năng mới:

| File (trong `code/`) | Thay đổi | Lý do |
| --- | --- | --- |
| `pubspec.yaml`, `pubspec.lock` | Nâng phiên bản thư viện; `dependency_overrides: html: 0.15.4` | Thư viện cũ không biên dịch được trên Flutter mới |
| `lib/ui/recipe_card.dart`, `recipes/recipe_details.dart`, `bookmarks/bookmarks.dart` | `Image.network(..., webHtmlElementStrategy: WebHtmlElementStrategy.prefer)` | Ảnh bị chặn CORS khi chạy trên web |
| `lib/network/spoonacular_model.dart`, `.g.dart` | `preparationMinutes`, `cookingMinutes` thành `int?` | API trả `null`, làm trang chi tiết bị trống |
| `lib/network/spoonacular_service.dart` | `apiKey` có sẵn key mặc định, có thể thay bằng `--dart-define` | Chạy được ngay, vẫn đổi key được khi hết lượt |
| **Mở rộng:** `spoonacular_service.dart`, `.chopper.dart`, `service_interface.dart`, `mock_service.dart`, `ui/recipes/recipe_list.dart` | Thêm `@Query('type')` và hàng nút `ChoiceChip` lọc món theo loại (Main course, Dessert, Salad, Soup, Breakfast) | Tính năng em tự làm thêm; server Spoonacular lọc theo tham số `type` |
| `ui/recipes/recipe_list.dart` | "No Results" thành "Không có kết quả" | Việt hóa thông báo |

## Demo

| Tìm kiếm "pasta" | Chi tiết món |
| --- | --- |
| ![Tìm kiếm](screenshots/search.jpg) | ![Chi tiết](screenshots/detail.jpg) |

## Nguồn tham khảo

- Sách *Flutter Apprentice*, 4th Edition, Kodeco, Chương 12: Networking in Flutter.
- Source code gốc: <https://github.com/kodecocodes/flta-materials> (nhánh `editions/4.0`). Bản quyền code gốc thuộc Kodeco, xem `code/LICENSE-KODECO.txt`.
- Spoonacular Food API: <https://spoonacular.com/food-api>.
