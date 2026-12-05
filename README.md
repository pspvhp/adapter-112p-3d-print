# Adapter 112-Pin — 3D Print Files (V1 & V2 Final R2)

Gói file thuần in 3D (`.stl` & `.3mf`) tách riêng cho `2` phiên bản, đã chuẩn hoá lần cuối:
- **Bỏ rãnh `H1/H2`** về mặt phẳng trơn trên cả 2 bản (`Z = 0` phẳng liền, `Z3` đặc phẳng).
- **Toàn bộ `8/8` vít bắt cùng `1` chiều** từ mặt đáy `Z = 0` hướng lên trên (`+Z`): đầu ốc âm gọn ở mặt đáy `01`, đai ốc 6 cạnh M3 DIN 934 âm gọn trên đỉnh nắp `02` (và thanh `03` / thanh gài kim loại zin).
- **Bỏ `2` chốt cố định dây `SR1/SR2`** và **bỏ `100%` cột chống giữa khoang** để trống tối đa cho bảng mạch ruột.
- **Thuần in 3D không cần Support (`Supports = OFF`, `Layer = 0.20 mm`)** & **`100%` bu-lông phổ thông** (`M3×25`, `M3×16`, `M2.5×6`).

## Tải Nhanh File ZIP Tách Riêng (GitHub Release `v1.1`)

| Phiên bản | Mục đích | File ZIP (thuần `.stl` + `.3mf`) | Số file trong ZIP | Tải trực tiếp |
|---|---|---|---|---|
| **Version 1 (`REV 3DP-V1-FINAL-R2`)** | Đầu cắm nhựa mới + PCB mới (`4` món in: `01, 02, 03, 04×2`) | `GOI_IN_3D_V1_DAU_CAM_MOI.zip` (`3.51 MB`) | `10` file (`4` STL + `6` 3MF) | [Tải V1 ZIP](https://github.com/pspvhp/adapter-112p-3d-print/releases/download/v1.1/GOI_IN_3D_V1_DAU_CAM_MOI.zip) · [Trong repo](V1_DAU_CAM_MOI/GOI_IN_3D_V1_DAU_CAM_MOI.zip) |
| **Version 2 (`REV 3DP-V2-FINAL-R2`)** | Thay vỏ thiết bị gốc, giữ nguyên ruột & thanh gài kim loại zin (`3` món in: `01, 02, 04×2`) | `GOI_IN_3D_V2_THAY_VO_GOC.zip` (`3.19 MB`) | `8` file (`3` STL + `5` 3MF) | [Tải V2 ZIP](https://github.com/pspvhp/adapter-112p-3d-print/releases/download/v1.1/GOI_IN_3D_V2_THAY_VO_GOC.zip) · [Trong repo](V2_THAY_VO_GOC/GOI_IN_3D_V2_THAY_VO_GOC.zip) |

## Thông Số Cắt Lớp (Bắt Buộc)
- **Vật liệu:** PETG / ABS / ASA / PA-CF (`Nozzle = 0.40 mm`)
- **Chiều cao lớp:** **`Layer Height = 0.20 mm`** (để `14` màng cầu `0.20 mm` trong các lỗ ốc chìm hoạt động đúng `1` lớp in)
- **Support:** **`Supports = OFF`** (`100%` chi tiết đặt sẵn phẳng `Z = 0.00 mm`)
- **Độ cứng:** `5–6` tường chu vi (`Wall Loops`), `35–40%` Gyroid infill (`100%` tường đặc cho `03` & `04`)

## Bu-lông & Đai Ốc Phổ Thông (Tất Cả Bắt Cùng 1 Chiều Từ Đáy `Z = 0` Lên)

| Vị trí | V1 (`REV 3DP-V1-FINAL-R2`) | V2 (`REV 3DP-V2-FINAL-R2`) |
|---|---|---|
| `B1..B6` (`6×`) Khóa 2 nửa vỏ | `6× M3×25` (từ đáy lên) + `6×` Đai ốc 6 cạnh M3 DIN 934 (đỉnh nắp `02`) | `6× M3×25` (từ đáy lên) + `6×` Đai ốc 6 cạnh M3 DIN 934 (đỉnh nắp `02`) |
| `H3/H4` (`2×`) Khóa đầu jack | `2× M3×16` (từ đáy lên) + `2×` Đai ốc M3 DIN 934 (trên thanh `03`) | `2× M2.5×6` (từ đáy lên, hoặc ốc zin M2.5 cũ vào thanh kim loại zin) |

## SHA-256 Checksums (`v1.1`)
```text
3759a790a67cd7a44130812f6011399aef581202cc8ebcb7d6aefda181e5104e  GOI_IN_3D_V1_DAU_CAM_MOI.zip
e187fc82f74f66fa57b9cdeed2329cf0bab5490d3efcfc8e62962872dbdb54c1  GOI_IN_3D_V2_THAY_VO_GOC.zip
```
