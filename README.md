# Dòng Đạo

Game trình duyệt về Đạo Đức Kinh. Bạn là một giọt nước, đi từ suối nguồn về biển qua sáu chương kinh.

**Chơi ngay: https://evilcoder13.github.io/daoduckinh/**

![Màn hình mở đầu và ba chặng Như nước, Chỗ trống, Mềm thắng cứng](docs/man-hinh.jpg)

> Muốn đi đủ 81 chương? Xem bản đầy đủ: [chơi](https://evilcoder13.github.io/daoduckinh-full/) · [mã nguồn](https://github.com/evilcoder13/daoduckinh-full).

## Cách chơi

Giữ để lái giọt nước, nhưng càng lái thì nước càng đục. Buông ra thì nước trong lại và tự lách qua đá. Phần khó là biết lúc nào nên buông.

| Thao tác | Chuột, cảm ứng | Bàn phím |
|---|---|---|
| Lái | Giữ về phía muốn đi | Phím mũi tên hoặc WASD |
| Để nước đưa đi | Buông ra | Thả phím |
| Tạm dừng | Nút Dừng | Esc |
| Tắt, bật tiếng | Nút ở màn hình đầu | M |

## Sáu chặng

| Chặng | Chương |
|---|---|
| Như nước | 8 |
| Đục và trong | 15 |
| Chỗ trống | 11 |
| Biết đủ | 44 |
| Mềm thắng cứng | 78 |
| Về cội | 16 |

Mỗi chặng có ba ấn:

- **Sương:** nhặt từ 60% số giọt sương. Riêng chặng *Biết đủ* thì chỉ lấy 5 đến 7 phần, nhiều hơn là hỏng.
- **Giữ nước:** mất nước không quá 2 lần.
- **Buông:** thả tay ít nhất 60% thời gian.

Tiến độ được lưu trong trình duyệt bạn đang dùng.

## Chạy trên máy

Tải mã nguồn về rồi mở `index.html` bằng trình duyệt. Không cần cài đặt, không cần mạng.

```sh
git clone https://github.com/evilcoder13/daoduckinh.git
```

## Mã nguồn

HTML, CSS và JavaScript thuần, không dùng thư viện. Hình và tiếng đều do mã tạo ra lúc chạy.

| Tệp | Nội dung |
|---|---|
| `index.html`, `style.css` | Khung trang và giao diện |
| `levels.js` | Sáu chặng và lời kinh |
| `main.js` | Luật chơi, điều khiển, lưu tiến độ |
| `paint.js` | Vẽ tranh thủy mặc trên Canvas 2D |
| `audio.js` | Tiếng đàn và tiếng nước bằng Web Audio |

## Về lời kinh

Phần chữ Hán theo bản Vương Bật. Âm Hán Việt và lời Việt do dự án tự soạn và **đang chờ hiệu đính**, chưa nên dùng để trích dẫn. Nếu thấy chỗ sai, xin [mở một issue](https://github.com/evilcoder13/daoduckinh/issues).

## Đếm lượt chơi

Trang web chính thức dùng Google Analytics (qua Google Tag Manager) để biết có bao nhiêu lượt ghé và người chơi hay dừng ở chặng nào. Google Analytics có đặt cookie. Muốn không bị đếm, bấm **Đừng đếm tôi** ở màn hình đầu.

Bản chạy trên máy hoặc đặt ở địa chỉ khác không gửi gì cả. Phần này nằm trọn trong `stats.js`.

## Giấy phép

- **Mã nguồn, hình và tiếng của game:** [MIT](LICENSE).
- **Âm Hán Việt và lời Việt của kinh** (trong `levels.js`): [CC BY 4.0](LICENSE-CC-BY-4.0). Bạn được dùng lại và sửa đổi, miễn là ghi nguồn, dẫn link giấy phép và nói rõ nếu có sửa. Ví dụ: “Lời Việt: evilcoder13, dự án Dòng Đạo (https://github.com/evilcoder13/daoduckinh), CC BY 4.0”.
- **Nguyên văn chữ Hán:** thuộc phạm vi công cộng.
