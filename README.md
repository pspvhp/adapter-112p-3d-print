# Adapter 112-Pin — 3D Print Files (V1 & V2 Final)

Gói file thuần in 3D (`.stl` & `.3mf`, đã tắt `Supports = OFF`, chuẩn hoá độ dày vỏ/hốc ốc chìm, `0` cột chống giữa khoang và `100%` bu-lông phổ thông) tách riêng cho 2 phiên bản:

## Tải Nhanh File ZIP Tách Riêng (GitHub Releases)

| Phiên bản | Mục đích | File ZIP (thuần `.stl` + `.3mf`) | Số file trong ZIP | Tải trực tiếp |
|---|---|---|---|---|
| **Version 1 (`REV 3DP-V1-FINAL`)** | Đầu cắm nhựa mới + PCB mới (`4` món in: `01, 02, 03, 04×2`) | `GOI_IN_3D_V1_DAU_CAM_MOI.zip` (`4.17 MB`) | `10` file (`4` STL + `6` 3MF) | [Tải V1 ZIP](https://github.com/pspvhp/adapter-112p-3d-print/releases/download/v1.0/GOI_IN_3D_V1_DAU_CAM_MOI.zip) · [Trong repo](V1_DAU_CAM_MOI/GOI_IN_3D_V1_DAU_CAM_MOI.zip) |
| **Version 2 (`REV 3DP-V2-FINAL`)** | Thay vỏ thiết bị gốc, giữ nguyên ruột & thanh gài kim loại zin (`3` món in: `01, 02, 04×2`) | `GOI_IN_3D_V2_THAY_VO_GOC.zip` (`3.90 MB`) | `8` file (`3` STL + `5` 3MF) | [Tải V2 ZIP](https://github.com/pspvhp/adapter-112p-3d-print/releases/download/v1.0/GOI_IN_3D_V2_THAY_VO_GOC.zip) · [Trong repo](V2_THAY_VO_GOC/GOI_IN_3D_V2_THAY_VO_GOC.zip) |

## Thông Số Cắt Lớp (Bắt Buộc)
- **Vật liệu:** PETG / ABS / ASA / PA-CF (`Nozzle = 0.40 mm`)
- **Chiều cao lớp:** **`Layer Height = 0.20 mm`** (để màng cầu `0.20 mm` trong các lỗ ốc chìm hoạt động đúng `1` lớp in)
- **Support:** **`Supports = OFF`** (`100%` chi tiết đặt sẵn phẳng `Z = 0.00 mm`)
- **Độ cứng:** `5–6` tường chu vi (`Wall Loops`), `35–40%` Gyroid infill (`100%` tường đặc cho `03` & `04`)

## Bu-lông & Đai Ốc Phổ Thông Cần Chuẩn Bị

| Vị trí | V1 (`REV 3DP-V1-FINAL`) | V2 (`REV 3DP-V2-FINAL`) |
|---|---|---|
| `B1..B6` (`6×`) Khóa 2 nửa vỏ | `6× M3×25` + `6×` Đai ốc 6 cạnh M3 (DIN 934) | `6× M3×25` + `6×` Đai ốc 6 cạnh M3 (DIN 934) |
| `SR1/SR2` (`2×`) Giữ bó dây | `2× M3×10` (kẹp P `1.0–1.4 mm`) hoặc `M3×12` + `2×` Đai ốc M3 | `2× M3×10` (kẹp P `1.0–1.5 mm`) hoặc `M3×12` + `2×` Đai ốc M3 |
| `H3/H4` (`2×`) Khóa đầu jack | `2× M3×16` + `2×` Đai ốc M3 (vào Thanh `03`) | `2× M2.5×6` (hoặc ốc zin M2.5 cũ vào thanh kim loại zin) |
| `H1/H2` (`2×`) Bắt PCB | `2× M2×8` hoặc `M2.5×8` (vào trụ đồng `5.60 mm`) | `2× M2.5×8` + long-đen & đai ốc M2.5 |

## SHA-256 Checksums
```text
27021f9fce763f85f14ee93d333113fbf9bf579895ae00120ee4b1150e3653a2  GOI_IN_3D_V1_DAU_CAM_MOI.zip
e3e85f4524c5a270137727bbe418c859a1d805db342e3d4f0a578166a7363b31  GOI_IN_3D_V2_THAY_VO_GOC.zip
```
