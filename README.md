# htgroupdriver

Kho driver máy in nhiệt cho tool DriverInBill (auto cài + test driver, client-server).

## Cách dùng

Mỗi driver = 1 GitHub Release:
- Tag = `driver_id` (vd `xprinter-pos-v8-2`)
- - Asset = `<driver_id>-v<version>.zip`
 
  - Client DriverInBill đọc URL release từ `catalog/drivers.csv` (ship trong installer) → tải direct, không qua proxy.
 
  - ## License
 
  - MIT cho repo. Driver files giữ license gốc của hãng.
