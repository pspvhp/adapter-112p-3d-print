# Adapter 112-Pin — 3D Print Files (V1 & V2 Final R3 — Precision Instrument)

Gói file thuần in 3D (`.stl` & `.3mf`) tách riêng cho `2` phiên bản thuộc bản thiết kế **R3 Precision Instrument (`v1.2`)**:
- **Đuôi loe đối xứng 2 mặt R3 (`±4.50 mm`):** Vuốt dốc mượt từ `Y = 48.0 mm` về phía đuôi cáp (`29.70 -> 38.44 mm` ở V1; `29.80 -> 38.58 mm` ở V2), **giữ nguyên `100%` kích thước lòng khoang ruột**, gân chịu lực, chốt định vị `AL1..AL4` và ngàm giữ cáp.
- **Hoàn thiện ngoại thất chuẩn thiết bị đo công nghiệp (Precision-Instrument Finish):** Vát mép đuôi lớn (`C2.20 mm` V1 / `C1.90 mm` V2), đường rãnh bóng khớp nắp `C0.80 mm` (shadow groove), `8` rãnh tỳ ngón tay dọc hai hông vát `45°` (flank serrations), `6` gờ mũi tên kéo rút (chevrons) trên cả `2` mặt dốc trên/dưới kèm đường gân chuyển tiếp tại `Y = 48 mm`, ô gắn tem nhãn chìm `64 × 20 mm` (nameplate bay) và ký hiệu `PIN 1 ▲` khắc âm rõ nét.
- **Đồng nhất `8/8` bu-lông phổ thông bắt cùng `1` chiều từ đáy lên (`+Z`):** Toàn bộ đầu ốc mặt dưới (`01`) và đai ốc 6 cạnh M3 DIN 934 trên nắp (`02`) nằm âm gọn trong các giếng khoét sâu mở thông suốt qua phần đuôi loe; mặt trước phẳng trơn (không có rãnh `H1/H2`), lòng khoang trống hoàn toàn (bỏ `SR1/SR2` và `0` cột chống giữa khoang).

## Tải Nhanh File ZIP Tách Riêng (GitHub Release `v1.2`)

| Phiên bản | Mục đích | File ZIP (thuần `.stl` + `.3mf`) | Số file trong ZIP | Tải trực tiếp |
|---|---|---|---|---|
| **Version 1 (`REV 3DP-V1-FINAL-R3`)** | Đầu cắm nhựa mới + PCB mới (`4` món in: `01, 02, 03, 04×2`) | `GOI_IN_3D_V1_DAU_CAM_MOI.zip` (`3.19 MB` / `3,341,341 bytes`) | `10` file (`4` STL + `6` 3MF) | [Tải V1 ZIP (`v1.2`)](https://github.com/pspvhp/adapter-112p-3d-print/releases/download/v1.2/GOI_IN_3D_V1_DAU_CAM_MOI.zip) · [Trong repo](V1_DAU_CAM_MOI/GOI_IN_3D_V1_DAU_CAM_MOI.zip) |
| **Version 2 (`REV 3DP-V2-FINAL-R3`)** | Thay vỏ thiết bị gốc, giữ nguyên ruột & thanh gài kim loại zin (`3` món in: `01, 02, 04×2`) | `GOI_IN_3D_V2_THAY_VO_GOC.zip` (`2.83 MB` / `2,970,169 bytes`) | `8` file (`3` STL + `5` 3MF) | [Tải V2 ZIP (`v1.2`)](https://github.com/pspvhp/adapter-112p-3d-print/releases/download/v1.2/GOI_IN_3D_V2_THAY_VO_GOC.zip) · [Trong repo](V2_THAY_VO_GOC/GOI_IN_3D_V2_THAY_VO_GOC.zip) |

## Thông Số Cắt Lớp Slicer (Khuyến Nghị Chuẩn R3)
- **Vật liệu:** PETG / ABS / ASA / PA-CF (`Nozzle = 0.40 mm`), toàn bộ file đã xoay sẵn đúng mặt bàn in (`Z_min = 0.000 mm`).
- **Chiều cao lớp:** **`Layer Height = 0.20 mm`** (bắt buộc để `14× 0.20 mm` màng cầu hy sinh trong các lỗ ốc chìm trên vỏ `01` và nắp `02` in đúng `1` lớp cầu nối).
- **Support (Cấu hình thật theo hình học đuôi loe R3):**
  - Vỏ dưới `01` & Nắp trên `02` (hoặc `PLATE_A` / `PLATE_B`): Bật **`Tree Support (On Build Plate Only)`** để đỡ mặt dốc loe phía ngoài tiếp xúc từ bàn in — **`0%` support bên trong lòng khoang** (`0.0000 mm²` overhang `>45°` trong toàn bộ lòng khoang ruột, gân và hốc ốc).
  - Thanh giữ đầu cắm `03` & Kẹp cáp `04 ×2` (khi in lẻ): **`Supports = OFF`**.
- **Độ cứng:** `5–6` tường chu vi (`Wall Loops`), `35–40%` Gyroid infill (`100%` tường đặc cho `03` & `04`).

## Kích Thước Bao Khi Đặt Lên Bàn In (`Z_min = 0.000 mm`)

| Phiên bản | Chi tiết STL | Số tam giác | Kích thước in `X × Y × Z` (mm) | Ghi chú Support |
|---|---|---:|---:|---|
| **V1 (`3DP-V1-FINAL-R3`)** | `stl/01_THAN_VO_DUOI_IN_3D_x1.stl` | `45,144` | `190.0 × 127.0 × 26.672` | `Tree Support (On Build Plate Only)` (`0%` lòng khoang) |
| **V1 (`3DP-V1-FINAL-R3`)** | `stl/02_NAP_VO_TREN_IN_3D_x1.stl` | `18,552` | `190.0 × 127.0 × 13.772` | `Tree Support (On Build Plate Only)` (`0%` lòng khoang) |
| **V1 (`3DP-V1-FINAL-R3`)** | `stl/03_THANH_GIU_DAU_CAM_IN_3D_x1.stl` | `7,854` | `179.4 × 13.25 × 11.500` | `Supports = OFF` |
| **V1 (`3DP-V1-FINAL-R3`)** | `stl/04_THANH_CHAN_3_DAY_SAU_IN_3D_x2.stl` | `25,988` | `53.6 × 7.20 × 9.400` | `Supports = OFF` (`×2` chiếc) |
| **V2 (`3DP-V2-FINAL-R3`)** | `stl/01_THAN_VO_DUOI_THAY_VO_GOC_x1.stl` | `43,386` | `190.0 × 128.0 × 22.791` | `Tree Support (On Build Plate Only)` (`0%` lòng khoang) |
| **V2 (`3DP-V2-FINAL-R3`)** | `stl/02_NAP_VO_TREN_THAY_VO_GOC_x1.stl` | `17,938` | `190.0 × 128.0 × 17.791` | `Tree Support (On Build Plate Only)` (`0%` lòng khoang) |
| **V2 (`3DP-V2-FINAL-R3`)** | `stl/04_THANH_DO_DAY_GOC_x2.stl` | `25,988` | `53.6 × 6.20 × 9.400` | `Supports = OFF` (`×2` chiếc) |

## Bu-lông & Đai Ốc Phổ Thông (`8/8` Vít Bắt Cùng 1 Chiều Từ Đáy Lên `+Z`)

| Vị trí | V1 (`REV 3DP-V1-FINAL-R3`) | V2 (`REV 3DP-V2-FINAL-R3`) |
|---|---|---|
| `B1..B6` (`6×`) Khóa 2 nửa vỏ | `6× M3×25` (từ đáy lên) + `6×` Đai ốc 6 cạnh M3 DIN 934 (giếng âm trên nắp `02`) | `6× M3×25` (từ đáy lên) + `6×` Đai ốc 6 cạnh M3 DIN 934 (giếng âm trên nắp `02`) |
| `H3/H4` (`2×`) Khóa đầu jack | `2× M3×16` (từ đáy lên) + `2×` Đai ốc M3 DIN 934 (trên thanh `03`) | `2× M2.5×6` (từ đáy lên, hoặc ốc zin M2.5 cũ vào thanh kim loại zin) |

## SHA-256 Checksums (`v1.2`)
```text
4548b97122fd9ad30927815a9d1bf1f0f9bfca6d7647279217deeaed13055ea7  GOI_IN_3D_V1_DAU_CAM_MOI.zip
547697ea791061a6a3d4196d02768671d255b01dc3fd5f6e96b82edbe9717fa6  GOI_IN_3D_V2_THAY_VO_GOC.zip
```
