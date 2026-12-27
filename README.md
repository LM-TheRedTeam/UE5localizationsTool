# UE5localizationsTool

[Tiếng Việt](#tiếng-việt) · [English](#english)

## Tiếng Việt

**Công cụ Việt hóa game Unreal Engine 4 và 5 trên Windows, phát triển bởi LM.**

UE5localizationsTool giúp bạn tìm vị trí tài nguyên bản địa hóa, chỉnh sửa văn bản, trao đổi bản dịch qua TXT hoặc Excel và đóng gói patch IoStore cho các asset được hỗ trợ.

## Tải và chạy

Tải `UE5localizationsTool.exe` trong mục **Assets** rồi mở trực tiếp trên Windows 10 hoặc 11 x64. Bản phát hành hiện tại là **3.11.0**. [Tải bản mới nhất](https://github.com/LM-TheRedTeam/UE5localizationsTool/releases/latest)

### Mới trong 3.11.0

- Thêm **Tools → Đồng bộ Update…** để ghép bản dịch cũ vào LocRes mới và rà soát phần thay đổi bằng Excel.

### Có từ 3.10.7

- Khi mở LocRes, hộp tiến độ hiện số dòng đã đọc và phần trăm nếu định dạng có tổng số dòng. Với LocRes v0/v1 có nhiều Namespace, hộp hiện số dòng đã đọc trong lúc mở. **100%** xuất hiện khi bảng sẵn sàng.
- Cuộn LocRes lớn mượt hơn và menu con mở nhanh hơn khi rê chuột.
- Đã kiểm tra trên Windows với LocRes mẫu 300.000 dòng. Xem chi tiết trong ghi chú phát hành.

## Tính năng

| Tính năng | Phạm vi hỗ trợ |
| --- | --- |
| **Biên tập LocRes** | Đọc và lưu `.locres` v0–v3, giữ Namespace, Key, Hash và thứ tự văn bản. |
| **Bảng chỉnh sửa** | Bốn cột **Key**, **Speaker**, **Text**, **Hash**. Hỗ trợ kéo thả, tự xuống dòng, tìm kiếm, thay thế, hoàn tác, làm lại và đánh dấu dòng đã sửa. |
| **Xuất và nhập bản dịch** | TXT **No names**, TXT **With names** và Excel `.xlsx`. Xử lý một tệp hoặc quét cả thư mục con đối với các định dạng hỗ trợ. |
| **Asset Unreal** | Mở OEIText của *Avowed* và LocalizationDB của *S.T.A.L.K.E.R. 2* trong bảng chính. Đọc các `.uasset` và `.umap` tương thích qua bộ đọc asset, có tùy chọn **Method 2**. |
| **Quét và trích xuất LocRes** | **File → Quét Text** tìm LocRes, LocMeta và một số asset text trong PAK hoặc IoStore. Hỗ trợ nhập AES Key khi được yêu cầu, trích LocRes đã chọn theo cây thư mục trong gói và mở ngay để dịch. |
| **SpeakerMap** | Tạo, lưu và nhập SpeakerMap JSON cho LocRes. Dùng metadata của game khi có và đánh dấu các gợi ý cần kiểm tra. |
| **Texture và IoStore** | Thay texture tương thích bằng PNG. Tạo ZIP patch IoStore cho asset text hoặc texture được hỗ trợ. |
| **Giao diện** | Chế độ **Sáng/Tối**, hộp thoại tệp Windows và ghi nhớ các cột đã chọn. Cột **Hash** mặc định ẩn. |

## Bắt đầu dịch

1. **Mở tệp.** Kéo tệp có sẵn vào cửa sổ hoặc bấm **Ctrl+O**. Nếu chưa có LocRes, dùng **File → Quét Text**. Giữ các tệp đi kèm như `.uexp` hoặc `.ubulk` cạnh asset. Với LocalizationDB, mở một trong hai tệp rồi chọn ngôn ngữ cần dịch.
2. **Sửa hoặc xuất.** Bấm đúp vào ô **Text** để sửa. **Enter** xác nhận, **Shift+Enter** xuống dòng và **Esc** hủy. Để dịch bên ngoài tool, chọn **Tools → Xuất Text**.
3. **Nhập bản dịch.** Mở đúng tệp nguồn rồi bấm **Ctrl+I** hoặc kéo TXT/Excel vào bảng. Kiểm tra nội dung đã nhập trước khi lưu.
4. **Lưu kết quả.** Bấm **Ctrl+S**. Với LocRes, tên gợi ý có dạng `Game_New.locres`. Nếu chọn ghi đè tệp đang mở, tool tạo một bản `.bak` ở lần đầu và giữ bản sao đó cho các lần sau.

Sau khi xuất, nhập hoặc lưu, nút **Mở thư mục** trong thông báo dẫn tới vị trí của tệp liên quan.

### Quy tắc khi dịch TXT hoặc Excel

| Định dạng | Cách sửa |
| --- | --- |
| **No names TXT** | Giữ nguyên số dòng, thứ tự và các dòng trống. |
| **With names TXT** | Với LocRes, mỗi mục có dạng `Key=Text`. Chỉ sửa phần sau dấu `=` đầu tiên. Nếu Key trùng, giữ nguyên thứ tự. Với asset có tiêu đề hoặc marker riêng, giữ các dòng đó. |
| **Excel** | Điền cột **Bản dịch**, giữ nguyên Key, nội dung gốc và các sheet đi kèm. Ô dịch để trống sẽ giữ văn bản gốc. Muốn đặt nội dung thành chuỗi rỗng, dùng TXT hoặc sửa trực tiếp. |

Trong TXT và Excel do tool xuất, `<lf>` biểu thị LF và `<cf>` biểu thị CRLF. Giữ nguyên biến, thẻ định dạng và các cặp marker chú giải như `[[tip:1]]` và `[[/tip:1]]`.

### Dịch cả thư mục

Chọn **Tools → Xuất Text từ thư mục…** rồi chọn thư mục nguồn và xuất `TextAll.txt` hoặc `TextAll.xlsx`. Khi dịch xong, dùng **Tools → Nhập Text vào thư mục…** và chọn lại thư mục gốc. Sau khi xác nhận, bản dịch dùng tên thư mục ban đầu, còn thư mục gốc được giữ dưới hậu tố `_Backup`. Giữ các marker `[FILE]` khi dịch TXT.

### Đồng bộ bản dịch khi game cập nhật

1. Mở **LocRes của bản game mới**. Trong **Tools**, chọn **Đồng bộ Update… → Chọn bản dịch cũ…**. Chọn LocRes đã dịch, TXT With names dạng `Key=Text` hoặc Excel có cột Key. Với Excel do tool xuất, điền **Bản dịch**. Với Excel đơn giản, dùng cột **Text**, **Bản dịch** hoặc **Translation**.
2. Chọn thư mục lưu. Tool tạo thư mục `_Sync` chứa `_Synced.locres` và `Update_Review.xlsx`. Excel liệt kê Key mới, Key trùng, câu gốc thay đổi hoặc lệch thẻ và biến. Các dòng cần rà vẫn giữ văn bản của bản mới.
3. Điền các dòng cần sửa vào cột màu vàng **Bản sửa**. Giữ thẻ và biến như cột **Text mới**. Để trống những dòng chưa xử lý. Mở `_Synced.locres`, chọn **Đồng bộ Update… → Nhập Excel đã sửa…**, rồi bấm **Ctrl+S** khi muốn lưu. Bạn cũng có thể nhập khi đang mở LocRes bản mới nếu giữ Excel cạnh `_Synced.locres`.

Tool dùng **Namespace + Key** khi nguồn có Namespace. TXT With names chỉ ghép những Key duy nhất ở cả hai bản. TXT chỉ có bản dịch nên đối chiếu được thẻ và biến. Để phát hiện câu gốc đổi chữ và giữ nguyên thẻ, hãy dùng LocRes đã dịch có Hash gốc hoặc Excel có cột văn bản nguồn cũ.

### Quét game và trích xuất LocRes

1. Vào **File → Quét Text**. Trong cửa sổ **Quét Text từ folder Pak**, chọn thư mục cài game hoặc thư mục `Paks`.
2. Khi tool gặp gói cần AES Key trong lúc quét, nhập key của đúng bản game đang cài rồi tiếp tục. Bạn có thể bỏ qua gói đó.
3. Lọc theo ngôn ngữ hoặc đường dẫn. Với *Dead Island 2*, gõ `Game/en/Game.locres` rồi chọn dòng có ngôn ngữ `en`.
4. Bấm **Trích xuất LocRes** và chọn thư mục xuất. Nếu chọn `Exports`, ví dụ trên được lưu tại `Exports/DeadIsland/Content/Localization/Game/en/Game.locres`. Tool giữ cây thư mục như FModel và tự mở tệp vừa trích để dịch.

### Tìm nội dung cả ngoài LocRes

Vào **Tools → Tìm Text**, nhập từ hoặc cụm từ và chọn thư mục game hoặc `Paks`. Kết quả chỉ rõ đường dẫn, gói chứa và vị trí khớp trong LocRes, asset text tương thích hoặc tệp XML, JSON, CSV, TSV, TXT, SRT và VTT. Chọn **Trích xuất tệp** để lấy tệp theo đúng cây thư mục trong gói.

### Tìm Speaker

- **Tạo SpeakerMap** — Mở LocRes, chọn **Tools → Tạo SpeakerMap JSON (Tự Động)…**, rồi chọn thư mục Paks hoặc thư mục JSON asset đã xuất. Nếu được yêu cầu, nhập AES Key và chọn USMAP đúng bản game. Với một số game, tool có thể tạo USMAP từ EXE. Bộ đọc Speaker từ asset có thể cần **.NET 10 Runtime x64**.
- **Đọc kết quả** — Tên có hậu tố **`(Recheck)`** là gợi ý cần kiểm tra. Những mục thiếu dữ liệu xác minh hoặc có mâu thuẫn có thể để trống. Dùng **Tools → Nhập SpeakerMap JSON…** để áp dụng bảng Speaker đã lưu.

### Method 2 và đóng gói IoStore

**Method 2** là tùy chọn đọc cho một số `.uasset` và `.umap` kiểu cũ. Bật **Tools → Dùng Method 2** trước khi mở asset. Xuất và nhập lại TXT hoặc Excel bằng cùng chế độ đọc trong cửa sổ asset.

**Đóng gói IoStore** xuất hiện khi lưu asset text tương thích bằng **Ctrl+S** hoặc trong **Tools → Tạo Uasset từ PNG** với texture tương thích. Chọn thư mục `Paks` có `.utoc` và `.ucas` của đúng bản game đã trích asset. Kết quả là một ZIP chứa `.pak`, `.utoc` và `.ucas`. Với asset từ PAK thường hoặc khi chỉ có tệp trích rời, dùng **Xuất asset**.

## Một số game đã kiểm thử

| Game | Đã kiểm thử |
| --- | --- |
| **Dead Island 2** | Quét PAK với AES Key, tìm 14 LocRes và 1 LocMeta, rồi trích và mở LocRes tiếng Anh với 46.234 mục. |
| **The Blood of Dawnwalker** | SpeakerMap từ tài nguyên hội thoại và xuất, nhập, lưu LocRes. |
| **Acts of Blood Demo** | Dò tài nguyên PAK, xác minh Speaker và xử lý một số asset qua Method 2. |
| **Quarantine Zone: The Last Check** | LocRes, SpeakerMap và tạo patch IoStore cho texture tương thích. |
| **Avowed** | Chỉnh sửa OEIText, xuất nhập TXT/Excel và tạo patch IoStore cho BaseGame và D11. Đã đọc lại gói patch để xác minh dữ liệu. |
| **S.T.A.L.K.E.R. 2** | Đọc và lưu cặp LocalizationDB, xuất nhập theo ngôn ngữ và cập nhật offset. Đã kiểm tra trên tệp trích xuất. |
| **Sifu** | Đọc, xuất và nhập một số asset text qua Method 2. |

Khả năng mở asset, tìm Speaker hoặc tạo patch phụ thuộc vào cấu trúc tài nguyên và phiên bản cụ thể của game.

## Phím tắt

| Phím | Thao tác |
| --- | --- |
| `Ctrl+O` / `Ctrl+S` | Mở / Lưu |
| `Ctrl+I` | Nhập TXT hoặc Excel |
| `Ctrl+E` / `Ctrl+R` | Xuất No names TXT / With names TXT |
| `Ctrl+Shift+E` | Xuất Excel |
| `Ctrl+F` / `Ctrl+H` | Tìm kiếm / Thay thế |
| `Ctrl+Z` / `Ctrl+Y` | Hoàn tác / Làm lại |
| `F2` / `Enter` / `Shift+Enter` | Sửa ô / Xác nhận / Xuống dòng |

## Tùy chọn

- **Options → Cỡ chữ bảng** cho phép chọn cỡ chữ từ 8 đến 20 pt cho bảng và ô sửa trực tiếp.
- **Options → Thư mục trích xuất** đặt nơi hộp chọn thư mục mở ra khi trích xuất từ **Quét Text** hoặc **Tìm Text**. Bạn vẫn có thể đổi nơi lưu mỗi lần.
- **Options → Giao diện** có chế độ sáng, tối và năm màu gradient đồng bộ với thanh tiêu đề. **Options → Ngôn ngữ** có tiếng Việt, Anh, Pháp, Đức, Nhật và Hàn. Các cột hiển thị được chỉnh trong **View**.

## Cập nhật và hỗ trợ

Tool tự kiểm tra bản mới trên GitHub khi mở. Bạn cũng có thể vào **Help → Kiểm tra cập nhật…**. Khi bấm **Tải bản mới**, bản EXE hiển thị tiến trình, xác minh tệp tải về, thay EXE và mở lại tool. [Lịch sử phát hành](https://github.com/LM-TheRedTeam/UE5localizationsTool/releases)

Mục **Help → Hướng dẫn sử dụng** có các bước quét và trích LocRes, dịch bằng TXT/Excel, nhập cả thư mục, tạo SpeakerMap và đóng gói IoStore. Để báo lỗi, bấm **Báo lỗi** cạnh tên **LM** trên thanh trạng thái. Khi nhắn tin, ghi kèm phiên bản tool, tên game, loại tệp và nội dung lỗi để dễ kiểm tra. [Liên hệ LM trên Discord](https://discord.com/users/549126607202418708)

## English

**UE5localizationsTool** is a Windows localization editor for Unreal Engine 4 and 5 games, developed by LM.

### Download and run

Download `UE5localizationsTool.exe` under **Assets** and open it on Windows 10 or 11 x64. [Download the latest release](https://github.com/LM-TheRedTeam/UE5localizationsTool/releases/latest)

### New in 3.11.0

- **Tools → Sync Game Update…** carries over previous translations to an updated LocRes and exports an Excel review workbook.

### Added in 3.10.7

- When opening a LocRes file, the progress dialog shows the number of rows read and a percentage when the format provides the total. For LocRes v0/v1 with multiple namespaces, it reports the running row count. **100%** appears when the editor is ready.
- Large LocRes files scroll more smoothly, and submenus open sooner on hover.
- Tested on Windows with a 300,000-row LocRes fixture. See the release notes for details.

### What it supports

| Feature | Support |
| --- | --- |
| LocRes | Open and save `.locres` v0–v3 while preserving namespaces, keys, hashes and text order. |
| Editing | The grid shows **Key**, **Speaker**, **Text** and **Hash**. Drag and drop files, edit in place, find and replace text, and undo or redo changes. |
| Translation files | Export and import No names TXT, With names TXT and Excel. Process a single file or a supported folder tree. |
| Game archives | **File → Scan Text** locates localization files in PAK and IoStore archives. Extract a selected LocRes and open it in the editor. |
| Content search | **Tools → Find Text** searches supported text resources, including XML, JSON and subtitles. Results identify the archive and internal file. Extract a selected file with its original folder path. |
| Other assets | Edit supported Unreal assets, *Avowed* OEIText and the *S.T.A.L.K.E.R. 2* LocalizationDB pair. **Method 2** is available for some older `.uasset` and `.umap` files. |
| SpeakerMap | Generate or import speaker mappings for LocRes. Check any names marked **(Recheck)**. |
| Texture and IoStore | Replace supported textures with PNGs and package supported asset changes into an IoStore patch ZIP. |

### Quick start

1. Drop a localization file into the window or press **Ctrl+O**. If you only have the game files, select **File → Scan Text**, choose the game or Paks folder, then select a LocRes and click **Extract LocRes**. Enter the matching AES key if prompted.
2. Double-click a **Text** cell to edit it. Press **Enter** to confirm, **Shift+Enter** for a new line, or **Esc** to cancel. To translate outside the app, use **Tools → Export Text**.
3. Open the same source file, then press **Ctrl+I** to import your translation. Review the changes and press **Ctrl+S** to save. LocRes output defaults to a name such as `Game_New.locres`. If you overwrite the open LocRes, the app retains the first `.bak` copy.
4. For a whole folder tree, use **Tools → Export Text from Folder** and **Import Text into Folder**. Keep the `[FILE]` markers in TXT. After you confirm the import, the translated folder takes the original name and the original is retained with a `_Backup` suffix.

For **No names TXT**, preserve line order, line count and blank lines. For **With names TXT** exported from LocRes, keep each key and edit only what follows the first `=`. In **Excel**, fill the **Translation** column and leave the other sheets intact. Empty translation cells keep the original text. Preserve placeholders and formatting markers such as `<lf>`, `<cf>` and tooltip tags.

### Sync translations after a game update

1. Open the **new game's LocRes**. In **Tools**, select **Sync Game Update… → Choose previous translation…**. Choose a translated LocRes, a With names TXT in `Key=Text` format, or Excel with a Key column. In a workbook exported by the tool, use **Bản dịch** (Translation). In a simple workbook, use **Text**, **Bản dịch**, or **Translation**.
2. Choose an output folder. The tool creates a `_Sync` folder with `_Synced.locres` and `Update_Review.xlsx`. The workbook lists new or duplicate keys, source-text changes, and tag or placeholder mismatches. Rows awaiting review keep the new source text.
3. Enter corrections in the yellow **Bản sửa** (Revised translation) column. Preserve tags and placeholders from **Text mới** (New text). Leave rows you have yet to review blank. Open `_Synced.locres`, choose **Sync Game Update… → Import reviewed Excel…**, then press **Ctrl+S** to save. To import against the new source LocRes instead, keep the workbook beside `_Synced.locres`.

The tool matches by **Namespace + Key** when namespace data exists. With names TXT carries over only keys that occur once in both versions. TXT can flag tag and placeholder differences. Detect wording changes with a translated LocRes that retains source hashes or an Excel workbook that includes the previous source text.

### Options and support

- **Options → Table font size** changes the grid and inline editor from 8 to 20 pt.
- **Options → Extraction folder** sets the starting location for extraction from **Scan Text** or **Find Text**. You can choose a different location each time.
- **Options → Appearance / Language** lets you switch between light, dark and five gradient themes or choose one of six UI languages. **View** controls which columns are visible.
- **Help** provides the user guide and a manual update check. The app also checks GitHub Releases at startup and offers to download and install newer versions.

Asset, speaker and patch support depends on the game build and resource format. To report a problem, click **Report an Issue** beside **LM** and include the app version, game, file type and error message. [Contact LM on Discord](https://discord.com/users/549126607202418708)

