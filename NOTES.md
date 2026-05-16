# Ghi chú triển khai (BYOL Node Express -> Lambda)

## Tổng quan
Ứng dụng hiện tại là một server Express chạy cục bộ bằng Node.js. Khi đưa lên AWS Lambda, Lambda không chạy như một server luôn bật, mà chạy theo từng lần request. Vì vậy ta cần một lớp "chuyển đổi" để biến request/response của Lambda thành request/response của Express.

## SAM là gì?
SAM (Serverless Application Model) là bộ công cụ và cú pháp template của AWS giúp:
- Định nghĩa tài nguyên serverless bằng file YAML (Lambda, API Gateway, Log Group,...).
- Build và đóng gói code đúng chuẩn để deploy.
- Deploy nhanh bằng lệnh `sam build` và `sam deploy`.

Trong repo này, file `template.yaml` chính là SAM template.

## Mục tiêu
Đưa app Express lên Lambda với thay đổi tối thiểu, giữ `app.js` sạch (không phụ thuộc Lambda).

## Chiến lược đã chọn
Chiến lược A: dùng adapter `serverless-http`.

### Vì sao chọn cách này?
- **Ít thay đổi nhất**: chỉ thêm một file entrypoint và một dependency.
- **Giữ đúng kiến trúc**: `app.js` vẫn là Express thuần, không bị trộn logic Lambda.
- **Phổ biến và ổn định**: cộng đồng dùng nhiều, ít rủi ro hơn tự viết adapter.

## Thay đổi code/cấu hình (và lý do)
1) **Thêm file entrypoint cho Lambda: `lambda.js`**
   - Lambda cần một hàm handler. `serverless-http` giúp bọc Express app thành handler.
   - Vì sao cần file mới: để tách logic Lambda khỏi Express app (giữ sạch `app.js`).

2) **Thêm dependency `serverless-http`** trong `package.json`
   - Lambda phải có thư viện adapter này khi chạy thực tế.
   - `sam build` sẽ đóng gói node_modules vào artifact.

3) **Cập nhật `template.yaml`**
   - `Handler: lambda.handler` để SAM biết hàm Lambda nằm ở đâu.
   - Nếu không đúng handler, API Gateway sẽ trả 502.

## Kiểm tra local
Mục tiêu: đảm bảo app gốc vẫn chạy đúng trước khi deploy.

- `npm install`
- `npm start`
- `curl http://localhost:3000/`
- `curl http://localhost:3000/api/hello/Lan`
- `curl -X POST http://localhost:3000/api/echo -H 'Content-Type: application/json' -d '{"hi":"there"}'`

## Build và Deploy
Mục tiêu: đóng gói ứng dụng và triển khai lên AWS.

- `sam build`
  - SAM tạo thư mục build và đóng gói code + node_modules.
- `sam deploy --guided`
  - Khai báo stack name, region (us-west-2), cho phép tạo IAM role.
  - Lưu cấu hình vào `samconfig.toml` để lần sau deploy nhanh hơn.

## Kiểm thử trên Lambda (smoke test)
Mục tiêu: xác nhận hành vi trên cloud giống local.

- Lấy URL từ CloudFormation Output:
  - `export API=$(aws cloudformation describe-stacks --stack-name byol-node-express --region us-west-2 --query 'Stacks[0].Outputs[?OutputKey==`ApiUrl`].OutputValue' --output text)`
- Gọi thử API:
  - `curl $API`
  - `curl $API/api/hello/Lan`
  - `curl -X POST $API/api/echo -H 'Content-Type: application/json' -d '{"hi":"there"}'`

Kết quả trả về đúng như local, chứng tỏ adapter hoạt động chuẩn.

## Thông tin triển khai
- API Gateway URL: https://kfwhyu3neb.execute-api.us-west-2.amazonaws.com
![alt text](image.png)

## Cold start
Xem log cold start bằng lệnh:
- `sam logs --stack-name byol-node-express --region us-west-2 -t`

Từ log CloudWatch (dòng `REPORT` đầu tiên):
- Init Duration: 278.12 ms

## File đã thêm/cập nhật
- `lambda.js` (mới)
- `package.json` (thêm `serverless-http`)
- `template.yaml` (đặt Handler)
- `samconfig.toml` (SAM tự lưu tham số deploy)

## Ghi chú
- `app.js` không bị sửa theo yêu cầu bài.
- Region giữ `us-west-2` theo workshop.
