# BÁO CÁO THỰC TẬP TUẦN 5

Đề tài: Xây dựng ứng dụng di động đặt lịch và quản lý dịch vụ tại tiệm nail.
Sinh viên: Ngô Thị Minh Quang – 12523068; lớp 12523W.1.
Hướng dẫn: ThS. Vũ Xuân Thắng.
Kỳ báo cáo: 14–19/12/2026. Ngày cập nhật, đối chiếu bổ sung: 20/12/2026.

## I. MỤC TIÊU VÀ YÊU CẦU CỦA TUẦN

Sau phần giao diện ở tuần 4, em tập trung vào quản lý trạng thái, lưu dữ liệu cục bộ và kiểm tra dữ liệu nhập trong ứng dụng NailHouse. Mục tiêu là giữ các màn hình hiển thị thống nhất khi khách thêm hoặc bỏ yêu thích, lưu thông tin phiên làm việc và phản hồi rõ khi biểu mẫu chưa hợp lệ.

Theo kế hoạch tuần 5, sản phẩm cần có là mã nguồn xử lý trạng thái ứng dụng và lưu trữ phiên làm việc cục bộ. Em đối chiếu ba nhóm nội dung: dữ liệu dùng chung giữa các màn hình; dữ liệu cần đọc lại sau khi mở ứng dụng; điều kiện kiểm tra trước khi gửi yêu cầu. Báo cáo tập trung vào MyApp; backend được tham chiếu để phân biệt kiểm tra trên điện thoại với kiểm tra tại máy chủ.

Kỳ báo cáo là ngày 14–19/12/2026. Phần đối chiếu mã nguồn và kiểm tra bổ sung trong tài liệu được cập nhật ngày 20/12/2026. Những chức năng đã có từ các tuần trước được rà soát theo mục tiêu tuần 5, không xem toàn bộ chức năng hiện tại là phần mới phát triển trong tuần.

## II. NỘI DUNG THỰC HIỆN TRONG TUẦN

### 1.1. Phân loại trạng thái và lựa chọn cách quản lý

Ứng dụng sử dụng Context API kết hợp các hook của React. Context chia sẻ danh sách yêu thích, còn useState quản lý những giá trị chỉ phục vụ một màn hình như từ khóa, bộ lọc, ô nhập và trạng thái đang gửi. useEffect tải dữ liệu hoặc đọc dữ liệu cục bộ; useMemo tính danh sách hiển thị theo dữ liệu và lựa chọn hiện tại. Dự án chưa dùng Redux Toolkit hoặc một store tập trung cho toàn bộ ứng dụng.

| Nhóm trạng thái | Dữ liệu tiêu biểu | Cách quản lý hiện có |
| --- | --- | --- |
| Dùng chung | favorites, loading của yêu thích | FavoritesProvider và useFavorites trong Context API. |
| Biểu mẫu | Họ tên, điện thoại, mật khẩu, email, ghi chú | useState tại màn hình nhập liệu; không lưu mật khẩu vào AsyncStorage. |
| Hiển thị | Từ khóa, danh mục, bộ lọc lịch, giờ đang chọn | useState kết hợp lọc danh sách hoặc useMemo. |
| Tác vụ bất đồng bộ | loading, busy, sending, refreshing, error | Đổi trạng thái trước khi xử lý và kết thúc trong finally ở các tác vụ tương ứng. |
| Ngữ cảnh đặt lịch | serviceId, staffId, date, time, bookingId | Truyền tham số qua Expo Router; chưa phải bản nháp được lưu bền vững. |

Nguồn đối chiếu: contexts/FavoritesContext.tsx, app/_layout.tsx và các màn hình trong app/(tabs), app/(auth), app/booking của MyApp.

### 1.2. Chia sẻ danh sách yêu thích bằng Context API

FavoritesProvider được đặt bên ngoài Root Stack trong app/_layout.tsx. Những màn hình và thành phần nằm trong cây này có thể đọc danh sách bằng useFavorites mà không phải truyền dữ liệu lần lượt qua nhiều cấp component. Mỗi mục yêu thích có id, name, imageUrl tùy chọn và type để phân biệt dịch vụ với mẫu nail.

Hàm toggleFavorite kiểm tra id trong danh sách hiện tại. Nếu đã tồn tại, hàm tạo danh sách mới bằng filter để bỏ mục đó; nếu chưa có, hàm thêm mục bằng cách tạo mảng mới. Sau đó, setFavorites cập nhật giao diện và AsyncStorage.setItem lưu bản JSON. isFavorite giúp các thành phần xác định trạng thái biểu tượng trái tim.

Màn hình favorites.tsx lấy favorites, toggleFavorite và loading từ Context. Từ khóa tìm kiếm được giữ riêng tại màn hình; danh sách kết quả được lọc từ favorites theo tên. Khi danh sách rỗng hoặc không có kết quả phù hợp, ứng dụng hiển thị nội dung hướng dẫn thay cho vùng trống. Thao tác kéo để làm mới tại đây hiện chỉ thay đổi hiệu ứng trong 500 ms, chưa đọc lại AsyncStorage hoặc đồng bộ máy chủ.

### 1.3. Lưu và khôi phục dữ liệu cục bộ

Em sử dụng thư viện @react-native-async-storage/async-storage đã có trong dự án. Dữ liệu được lưu theo khóa và đọc bất đồng bộ. Danh sách yêu thích được chuyển sang JSON khi ghi, sau đó JSON.parse để đọc lại khi FavoritesProvider được khởi tạo. Trong lúc đọc, loading giữ giá trị true; khối finally trả loading về false kể cả khi dữ liệu đọc bị lỗi.

| Khóa hoặc dữ liệu | Cách lưu và phạm vi |
| --- | --- |
| @nailhouse_favorites | Lưu mảng FavoriteItem dưới dạng JSON. Khôi phục khi Provider khởi tạo; hiện dùng một khóa chung trên thiết bị. |
| nailhouse_token | Lưu chuỗi token nhận sau đăng nhập hoặc đăng ký. getToken đọc vào bộ nhớ; setToken ghi hoặc xóa khóa. |
| Dữ liệu tạm của biểu mẫu | Mật khẩu, ghi chú, lựa chọn ảnh và ngày giờ nằm trong state hoặc tham số điều hướng; không được lưu thành bản nháp cục bộ. |
| Dữ liệu máy chủ | Dịch vụ, hồ sơ, lịch hẹn và trạng thái thanh toán tiếp tục lấy từ API; không có cơ chế làm việc ngoại tuyến đầy đủ. |

Việc lưu yêu thích giúp ứng dụng có thể đọc lại danh sách đã lưu; điều đó không có nghĩa toàn bộ ảnh đã được tải về máy. imageUrl chỉ là địa chỉ ảnh, nên ảnh từ xa vẫn có thể cần kết nối mạng. Mã hiện tại cũng chưa đồng bộ danh sách yêu thích giữa các thiết bị hoặc phân tách danh sách theo tài khoản.

### 1.4. Quản lý thông tin phiên làm việc

services/api.ts tập trung xử lý token qua getToken và setToken. Biến tokenLoaded đánh dấu đã đọc bộ nhớ cục bộ; cachedToken giữ giá trị trong phiên chạy để tránh gọi getItem lặp lại cho từng yêu cầu. Khi có token, hàm api gắn thông tin vào header Authorization của yêu cầu. Mật khẩu do người dùng nhập không được lưu bởi hai hàm này.

auth.service.ts lưu token sau đăng nhập hoặc đăng ký thành công. Khi đăng nhập, dịch vụ kiểm tra vai trò CUSTOMER trước khi lưu token; tài khoản nhân viên hoặc quản trị không dùng cho ứng dụng khách hàng. Hàm logout gọi setToken(null), xóa khóa cục bộ và giá trị trong bộ nhớ. Màn hình Cá nhân thực hiện logout trước khi chuyển về đăng nhập.

Cần phân biệt việc có lưu token với tự động vào màn hình chính. Route mở đầu app/index.tsx hiện vẫn chuyển đến đăng nhập; tùy chọn rememberMe tại login.tsx chỉ thay đổi trạng thái ô chọn, chưa được truyền vào hàm login để quyết định có lưu phiên hay không. Hàm me trả null khi nhận 401, nhưng chưa có luồng chung tự xóa mọi token hết hạn và điều hướng lại trên toàn ứng dụng.

### 1.5. Giữ lựa chọn giữa các bước đặt lịch

Ngữ cảnh đặt lịch được truyền bằng tham số Expo Router. Các bước sau nhận serviceId, staffId, date và time để hiển thị lại lựa chọn; khi tạo lịch thành công, màn hình đặt cọc nhận bookingId. Cách này giữ dữ liệu khi chuyển bước trong luồng hiện tại, nhưng chưa khôi phục được bản nháp sau khi đóng hẳn ứng dụng.

Tại booking/confirm.tsx, selectedDate, selectedTime và slots quản lý ngày, giờ chọn và danh sách giờ trống. Hàm chooseDate bỏ chọn giờ cũ bằng setSelectedTime, bật loading rồi tải lại khả dụng. Nút tiếp tục chỉ có hiệu lực khi đã chọn giờ. Việc này hạn chế tiếp tục với lựa chọn chưa đầy đủ; backend vẫn phải kiểm tra lại giờ trống khi tiếp nhận lịch.

Tại bước review, note, email và photos được lưu trong state. Ảnh có thể thêm hoặc bỏ trước khi gửi và được giới hạn tối đa 6 mục. sending điều khiển trạng thái nút tiếp tục trong lúc tạo lịch. Dữ liệu ghi chú và ảnh chưa được lưu như bản nháp cục bộ; lỗi tải ảnh tùy chọn hiện có thể bị bỏ qua để tiếp tục sang bước đặt cọc, nên cần phản hồi rõ hơn cho người dùng.

### 1.6. Kiểm tra tính hợp lệ của dữ liệu nhập

Em chia kiểm tra thành hai lớp. Phía mobile phản hồi sớm đối với ô bắt buộc, xác nhận mật khẩu, điều khoản và email liên hệ. Phía backend tiếp tục kiểm tra định dạng, độ dài và dữ liệu trùng trước khi ghi CSDL. Những quy tắc chỉ xuất hiện ở backend không được mô tả là đã kiểm tra đầy đủ ngay tại biểu mẫu mobile.

| Biểu mẫu hoặc trường | Kiểm tra phía mobile | Đối chiếu phía backend |
| --- | --- | --- |
| Đăng nhập | Tài khoản sau trim và mật khẩu không được để trống. | Kiểm tra thông tin đăng nhập và trạng thái tài khoản. |
| Đăng ký | Họ tên, điện thoại, mật khẩu bắt buộc; hai mật khẩu phải khớp; đồng ý điều khoản. | Họ tên 2–100 ký tự; chuẩn hóa điện thoại về 10 số bắt đầu bằng 0. |
| Mật khẩu đăng ký | Đối chiếu nhập lại mật khẩu; chưa áp dụng đầy đủ quy tắc độ dài tại client. | passwordProblem chấp nhận độ dài từ 6 đến 72 ký tự theo xử lý hiện có. |
| Email đăng ký | trim và bỏ trường khi để trống; định dạng được máy chủ kiểm tra. | Email có giá trị phải đúng định dạng; kiểm tra email và điện thoại đã được sử dụng. |
| Email liên hệ đặt lịch | Cho phép bỏ trống; nếu có giá trị thì kiểm tra biểu thức định dạng trong finish. | Tiếp nhận và kiểm tra lại dữ liệu khi tạo lịch. |
| Ngày giờ và ảnh mẫu | Chọn giờ trước khi tiếp tục; bỏ giờ cũ khi đổi ngày; ảnh tối đa 6 mục. | Kiểm tra điều kiện lịch và giới hạn tải ảnh theo API tương ứng. |

Khi không hợp lệ, hàm xử lý dừng trước khi gọi tác vụ tương ứng và cập nhật thông báo lỗi. Khi gửi yêu cầu, busy hoặc sending giúp thay đổi trạng thái nút. Các cờ này giảm thao tác bấm lặp tại giao diện, nhưng không thay thế cơ chế xử lý yêu cầu trùng ở máy chủ. Hiện chưa có một component Input hoặc bộ quy tắc validation dùng chung cho toàn bộ biểu mẫu.

### 1.7. Tách trạng thái đang tải, rỗng và lỗi

Các màn hình dịch vụ, lịch hẹn và hồ sơ có biến trạng thái riêng để điều khiển hiển thị. Đang tải được biểu diễn bằng loading hoặc refreshing; không có kết quả được biểu diễn bằng danh sách rỗng; lỗi được giữ trong error để hiện nội dung và thao tác phù hợp. Việc tách các trạng thái giúp tránh hiển thị “không có dữ liệu” trong lúc yêu cầu chưa hoàn tất.

Danh sách lịch và hồ sơ sử dụng useFocusEffect để tải lại khi người dùng quay lại màn hình. Ở một số tác vụ, biến active được đặt lại khi rời màn hình để tránh cập nhật kết quả không còn cần thiết. Màn hình lịch hẹn phân biệt thông báo hết phiên 401 với lỗi kết nối. Đây là các xử lý hỗ trợ tính nhất quán; chưa thể xem là đã có cơ chế đồng bộ trạng thái tập trung cho toàn ứng dụng.

## III. KẾT QUẢ ĐẠT ĐƯỢC

### 2.1. Kết quả đối chiếu theo kế hoạch tuần 5

| Yêu cầu | Kết quả và giới hạn hiện tại |
| --- | --- |
| Quản lý trạng thái dùng chung | Có FavoritesProvider bao ngoài Root Stack; các thành phần truy cập qua useFavorites. |
| Lưu trữ cục bộ | Có lưu JSON yêu thích và token bằng AsyncStorage; chưa lưu bản nháp đặt lịch hoặc dữ liệu nghiệp vụ ngoại tuyến. |
| Lưu thông tin phiên | Có đọc, ghi, lưu đệm và xóa token. Tự vào màn hình chính và hành vi Ghi nhớ đăng nhập cần hoàn thiện. |
| Kiểm tra biểu mẫu | Có chặn dữ liệu thiếu và một số điều kiện tại client; backend kiểm tra bổ sung định dạng, độ dài và dữ liệu trùng. |
| Phản hồi giao diện | Có đang tải, đang gửi, rỗng, lỗi và tải lại tại các màn hình liên quan; cần thống nhất cách xử lý. |

### 2.2. Kiểm tra logic lưu trữ cục bộ

Ngày 20/12/2026, em kiểm tra trực tiếp các module TypeScript hiện có bằng AsyncStorage giả lập trong bộ nhớ và bộ mô phỏng hook tối thiểu cho FavoritesProvider. Kết quả đạt 9/9 trường hợp dưới đây. Các kiểm tra không ghi dữ liệu vào MySQL, không xác nhận giao diện iOS và không kiểm tra việc đóng, mở ứng dụng trên thiết bị thật.

| Mã | Nội dung kiểm tra và kết quả |
| --- | --- |
| KT01 | Chưa có token: getToken trả null — Đạt. |
| KT02 | Đọc token nhiều lần trong cùng module: getItem chỉ được gọi lần đầu — Đạt. |
| KT03 | setToken lưu token vào khóa và cập nhật bộ nhớ — Đạt. |
| KT04 | Khởi tạo lại module đọc được token đã lưu trong kho giả lập — Đạt. |
| KT05 | setToken(null) xóa token trong kho và bộ nhớ — Đạt. |
| KT06 | Thêm yêu thích cập nhật state và chuỗi JSON — Đạt. |
| KT07 | Bấm lại cùng mục: xóa khỏi danh sách và dữ liệu lưu — Đạt. |
| KT08 | Khởi tạo Provider mới: đọc lại danh sách yêu thích — Đạt. |
| KT09 | JSON không hợp lệ: danh sách giữ rỗng và loading kết thúc — Đạt. |

Kiểm tra kỹ thuật bổ sung trong phiên làm việc ngày 20/12: TypeScript tsc --noEmit không ghi nhận lỗi; Expo Doctor đạt 20/20; quá trình đóng gói JavaScript iOS thành công sau khi đồng bộ Expo SDK 58. Backend kết nối được MySQL; API health phản hồi ok và danh sách dịch vụ trả HTTP 200. Các kết quả này xác nhận môi trường kiểm tra sẵn sàng, không khẳng định toàn bộ luồng đặt lịch đã được kiểm thử đầu cuối.

## IV. PHẦN CẦN HOÀN THIỆN

Trước hết, em cần hoàn thiện luồng khôi phục phiên và gắn lựa chọn Ghi nhớ đăng nhập với cách lưu token. Cần có cách xử lý thống nhất khi phiên hết hạn, khi bộ nhớ cục bộ không đọc hoặc ghi được, đồng thời rà soát phương án lưu thông tin phiên phù hợp trước khi phát hành.

Danh sách yêu thích hiện dùng một khóa chung trên thiết bị; đăng xuất chỉ xóa token, không xóa hoặc chuyển danh sách theo tài khoản. Em cần xác định rõ dữ liệu thuộc thiết bị hay thuộc người dùng, bổ sung kiểm tra cấu trúc JSON và xử lý thao tác thêm, bỏ liên tiếp. Khi ghi yêu thích thất bại, mã hiện chỉ ghi lỗi ra console sau khi state đã đổi, nên giao diện có thể khác dữ liệu lưu cho lần mở tiếp theo.

Các quy tắc nhập liệu còn nằm rải rác trong màn hình. Em cần đưa những kiểm tra dùng chung về một nơi, bổ sung kiểm tra độ dài và định dạng tại client, xử lý tham số điều hướng thiếu hoặc sai và thông báo rõ khi ảnh tải lên chưa thành công. Luồng ngày giờ cần kiểm tra thêm trường hợp đổi ngày nhanh làm nhiều yêu cầu trả về khác thứ tự.

Chưa có kết quả kiểm thử trên thiết bị thật cho các tình huống mở lại ứng dụng, đổi tài khoản, mất mạng, bộ nhớ gặp lỗi hoặc thao tác đồng thời. Cần bổ sung minh chứng cho những tình huống này; không dùng ảnh giao diện tuần 4 để thay cho kết quả kiểm tra lưu trữ ở tuần 5.

## V. KẾ HOẠCH TUẦN TIẾP THEO

Sang tuần 6, em tập trung rà soát và hoàn thiện tích hợp REST API, xác thực người dùng và quyền hiển thị. Vì mã nguồn đã có lớp gọi API và token, công việc tiếp theo là kiểm tra luồng từ đăng nhập đến sử dụng dữ liệu thật, xử lý lỗi và xác nhận quyền truy cập thay vì mô tả như bắt đầu kết nối từ đầu.

| Nội dung dự kiến | Kết quả cần kiểm tra |
| --- | --- |
| Phiên làm việc | Khôi phục trạng thái đăng nhập; đăng xuất xóa đúng token; hết phiên có thông báo và điều hướng phù hợp. |
| Dữ liệu và quyền | Khách chỉ lấy hồ sơ, lịch và thanh toán của mình; tài khoản khác vai trò được xử lý đúng. |
| Đồng bộ sau thao tác | Danh sách và chi tiết được tải lại sau tạo, đổi, hủy lịch; phân biệt lỗi 401, 403, 409 với mất mạng. |
| Hoàn thiện tuần 5 | Thống nhất validation, xác định phạm vi yêu thích theo tài khoản, bổ sung phản hồi lỗi lưu cục bộ và tải ảnh. |
| Minh chứng thực tế | Thử trên iPhone; bổ sung Android khi có môi trường; ghi kết quả theo từng kịch bản và chụp trạng thái lỗi, rỗng, thành công. |

## VI. MINH CHỨNG MÃ NGUỒN VÀ ĐỐI CHIẾU

### 3.1. Các vị trí mã nguồn liên quan

MyApp/contexts/FavoritesContext.tsx: khai báo FavoriteItem, FavoritesProvider, loadFavorites, toggleFavorite và isFavorite. MyApp/app/_layout.tsx: gắn Provider ở cấp gốc. MyApp/app/(tabs)/favorites.tsx: đọc Context, lọc theo tên và hiển thị các trạng thái của danh sách.

MyApp/services/api.ts: khóa nailhouse_token, cachedToken, tokenLoaded, getToken và setToken. MyApp/features/auth/auth.service.ts: login, register, me và logout. MyApp/app/index.tsx, app/(auth)/login.tsx và app/(tabs)/profile.tsx: đối chiếu điểm vào ứng dụng, lựa chọn ghi nhớ và thao tác đăng xuất.

MyApp/app/(auth)/register.tsx: kiểm tra ô bắt buộc, xác nhận mật khẩu và điều khoản. MyApp/app/booking/confirm.tsx: đổi ngày, bỏ giờ cũ và tải lại khả dụng. MyApp/app/booking/review.tsx: kiểm tra email, quản lý ảnh và cờ sending. BE_Nail/src/controllers/auth.controller.js và src/lib/auth.js: các ràng buộc bổ sung phía máy chủ.

### 3.2. Trích đoạn và ý nghĩa xử lý

| Trích đoạn trong mã nguồn | Ý nghĩa đối với yêu cầu tuần 5 |
| --- | --- |
| AsyncStorage.getItem('@nailhouse_favorites') | Đọc chuỗi JSON đã lưu khi Provider được khởi tạo. |
| setFavorites(newFavorites) | Cập nhật danh sách dùng chung để các thành phần đọc Context nhận dữ liệu mới. |
| AsyncStorage.setItem('@nailhouse_favorites', JSON.stringify(newFavorites)) | Lưu danh sách sau thao tác thêm hoặc bỏ; đây là thao tác bất đồng bộ. |
| await AsyncStorage.removeItem(TOKEN_KEY) | Nhánh setToken(null) xóa thông tin phiên trong bộ nhớ cục bộ. |
| setSelectedDate(date); setSelectedTime(''); | Đổi ngày đồng thời bỏ giờ cũ để người dùng chọn lại. |
| if (password !== confirmPassword) | Dừng đăng ký và báo lỗi khi hai mật khẩu không giống nhau. |

Nguồn chính của báo cáo là mã nguồn dự án NailHouse tại thời điểm đối chiếu ngày 20/12/2026; cấu trúc và cách trình bày kế thừa ba báo cáo tuần 1–2, tuần 3 và tuần 4 do sinh viên cung cấp. Những hạn chế nêu trên được giữ lại để theo dõi ở tuần tiếp theo.
