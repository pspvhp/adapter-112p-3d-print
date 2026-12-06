# Adapter 112-Pin — 3D Print Files (V1 & V2 Final R6 — Unified Front-to-Tail Taper)

Gói file thuần in 3D (`.stl` & `.3mf`) tách riêng cho `2` phiên bản thuộc bản thiết kế **R6 Unified Front-to-Tail Taper (`v1.3`)**:
- **Vỏ ngoài dốc đối xứng đồng nhất 1:1 từ đầu cắm xuống đuôi (`29.40 -> 24.20 mm`):** Cả V1 và V2 cùng dùng chung một biên dạng nêm thẳng liên tục từ mặt đầu cắm (`Y = 0`) thuôn đều về đuôi cáp (`Y = 127/128 mm`), mặt đáy vát lên `0.00 -> +2.60 mm` và mặt nắp vát xuống `29.40 -> 26.80 mm` (`±1.17°`, bỏ hẳn phần loe ngược ở đuôi và bậc mũi ca-pô cũ), **giữ nguyên `100%` thể tích khoang ruột**, hệ gân chống ọp ẹp X-truss, chốt định vị `AL1..AL4` và ngàm giữ 3 cáp sau.
- **Nắp trên `02_NAP_VO_TREN` mỏng gọn & cân đối:** Nắp V1 cao `9.09 mm` (`PARTING_Z = 20.30 mm`); bản V2 căn giữa thanh gài kim loại zin lên `Z2 = 9.80 mm` / `PARTING_Z = 19.20 mm` giúp mặt trước cân gần `1:1:1` (`9.80` cằm / `9.40` thanh zin / `10.20` trán), đồng trục với 3 bó cáp sau và rút gọn chiều cao nắp `02` xuống `10.19 mm`.
- **Hai đầu hốc phẳng vuông 90° (không lỗ bo dog-bone):** Thanh giữ `03` bản V1 có hốc chữ nhật phẳng `141.94 × 6.78 mm` (cho đầu cắm `141.54 mm`); thân vỏ `01` bản V2 có hốc giữ thanh gài kim loại zin phẳng vuông `161.70 × 8.65 mm`, `0` góc khoét tròn dog-bone.
- **Hoàn thiện ngoại thất đồng bộ:** Vát mép chu vi liền mạch `C1.20 mm` (`C0.60 / C0.40 mm` ở mép trước), rãnh bóng khớp nắp `C0.80 mm`, `8` rãnh tỳ ngón tay dọc hai hông `45°`, khung + `6` gờ mũi tên kéo rút (chevrons `0.45 / 0.50 mm`) nghiêng đồng phẳng trên cả `2` mặt dốc trên/dưới, ô gắn tem nhãn chìm `64 × 20 mm` và ký hiệu `PIN 1 ▲` khắc âm sắc nét.
- **Đồng nhất `8/8` vít phổ thông bắt cùng `1` chiều từ đáy lên (`+Z`):** Chuẩn hóa `6× M3×20` + đai ốc 6 cạnh M3 DIN 934 trên cả hai bản (`Z_seat = 6.40 / 23.60 mm`, nằm âm gọn dưới mặt dốc kể cả ở vị trí đuôi `B5/B6`), mặt đáy phẳng không rãnh `H1/H2`, lòng khoang trống hoàn toàn (`0` chốt `SR1/SR2`, `0` cột chống giữa khoang).

## Tải Nhanh File ZIP Tách Riêng (GitHub Release `v1.3`)

| Phiên bản | Mục đích | File ZIP (thuần `.stl` + `.3mf`) | Số file trong ZIP | Tải trực tiếp |
|---|---|---|---|---|
| **Version 1 (`REV 3DP-V1-FINAL-R6`)** | Đầu cắm nhựa mới + PCB mới (`4` món in: `01, 02, 03, 04×2`, `358.67 g` PETG) | `GOI_IN_3D_V1_DAU_CAM_MOI.zip` (`3.12 MB` / `3,269,679 bytes`) | `10` file (`4` STL + `6` 3MF) | [Tải V1 ZIP (`v1.3`)](https://github.com/pspvhp/adapter-112p-3d-print/releases/download/v1.3/GOI_IN_3D_V1_DAU_CAM_MOI.zip) · [Trong repo](V1_DAU_CAM_MOI/GOI_IN_3D_V1_DAU_CAM_MOI.zip) |
| **Version 2 (`REV 3DP-V2-FINAL-R6`)** | Thay vỏ thiết bị gốc, giữ nguyên ruột & thanh gài kim loại zin (`3` món in: `01, 02, 04×2`, `349.74 g` PETG) | `GOI_IN_3D_V2_THAY_VO_GOC.zip` (`2.88 MB` / `3,019,551 bytes`) | `8` file (`3` STL + `5` 3MF) | [Tải V2 ZIP (`v1.3`)](https://github.com/pspvhp/adapter-112p-3d-print/releases/download/v1.3/GOI_IN_3D_V2_THAY_VO_GOC.zip) · [Trong repo](V2_THAY_VO_GOC/GOI_IN_3D_V2_THAY_VO_GOC.zip) |

## Thông Số Cắt Lớp Slicer (Khuyến Nghị Chuẩn R6)
- **Vật liệu:** PETG / ABS / ASA / PA-CF (`Nozzle = 0.40 mm`), toàn bộ file đã xoay sẵn đúng mặt bàn in (`Z_min = 0.000 mm`, mép đầu cắm rộng `190 mm` áp phẳng xuống bàn in cho độ bám vững).
- **Chiều cao lớp:** **`Layer Height = 0.20 mm`** (bắt buộc để `14× 0.20 mm` màng cầu hy sinh trong các lỗ ốc chìm trên vỏ `01` và nắp `02` in đúng `1` lớp cầu nối).
- **Support (Cấu hình thật theo mặt dốc ngoài `±1.17°` R6):**
  - Vỏ dưới `01` & Nắp trên `02` (hoặc `PLATE_A` / `PLATE_B`): Bật **`Tree Support (On Build Plate Only)`** để đỡ phần mặt dốc phía ngoài từ bàn in — **`0%` support bên trong lòng khoang** (`0.0000 mm²` overhang `>45°` trong toàn bộ khoang ruột, gân và hốc ốc).
  - Thanh giữ đầu cắm `03` & Kẹp cáp `04 ×2` (khi in lẻ): **`Supports = OFF`**.
- **Độ cứng:** `6` tường chu vi (`Wall Loops`), `35–40%` Gyroid infill (`100%` tường đặc cho `03` & `04`).

## Kích Thước Bao Khi Đặt Lên Bàn In (`Z_min = 0.000 mm`)

| Phiên bản | Chi tiết STL | Số tam giác | Kích thước in `X × Y × Z` (mm) | Ghi chú Support |
|---|---|---:|---:|---|
| **V1 (`3DP-V1-FINAL-R6`)** | `stl/01_THAN_VO_DUOI_IN_3D_x1.stl` | `44,130` | `190.0 × 127.0 × 22.288` | `Tree Support (On Build Plate Only)` (`0%` lòng khoang) |
| **V1 (`3DP-V1-FINAL-R6`)** | `stl/02_NAP_VO_TREN_IN_3D_x1.stl` | `18,458` | `190.0 × 127.0 × 9.088` | `Tree Support (On Build Plate Only)` (`0%` lòng khoang) |
| **V1 (`3DP-V1-FINAL-R6`)** | `stl/03_THANH_GIU_DAU_CAM_IN_3D_x1.stl` | `4,746` | `179.4 × 13.25 × 11.500` | `Supports = OFF` (hốc phẳng `141.94 × 6.78`, 0 dog-bone) |
| **V1 (`3DP-V1-FINAL-R6`)** | `stl/04_THANH_CHAN_3_DAY_SAU_IN_3D_x2.stl` | `25,988` | `53.6 × 7.20 × 9.400` | `Supports = OFF` (`×2` chiếc) |
| **V2 (`3DP-V2-FINAL-R6`)** | `stl/01_THAN_VO_DUOI_THAY_VO_GOC_x1.stl` | `42,140` | `190.0 × 128.0 × 21.192` | `Tree Support (On Build Plate Only)` (`0%` lòng khoang; hốc zin phẳng `161.70 × 8.65`) |
| **V2 (`3DP-V2-FINAL-R6`)** | `stl/02_NAP_VO_TREN_THAY_VO_GOC_x1.stl` | `17,922` | `190.0 × 128.0 × 10.192` | `Tree Support (On Build Plate Only)` (`0%` lòng khoang) |
| **V2 (`3DP-V2-FINAL-R6`)** | `stl/04_THANH_DO_DAY_GOC_x2.stl` | `25,988` | `53.6 × 6.20 × 9.400` | `Supports = OFF` (`×2` chiếc) |

## Bu-lông & Đai Ốc Phổ Thông (`8/8` Vít Bắt Cùng 1 Chiều Từ Đáy Lên `+Z`)

| Vị trí | V1 (`REV 3DP-V1-FINAL-R6`) | V2 (`REV 3DP-V2-FINAL-R6`) |
|---|---|---|
| `B1..B6` (`6×`) Khóa 2 nửa vỏ | `6× M3×20` (từ đáy lên) + `6×` Đai ốc 6 cạnh M3 DIN 934 (giếng âm trên nắp `02`) | `6× M3×20` (từ đáy lên) + `6×` Đai ốc 6 cạnh M3 DIN 934 (giếng âm trên nắp `02`) |
| `H3/H4` (`2×`) Khóa đầu jack | `2× M3×16` (từ đáy lên) + `2×` Đai ốc M3 DIN 934 (trên thanh `03`) | `2× M2.5×6` (từ đáy lên, hoặc tái dùng ốc zin M2.5 vào thanh kim loại zin; lỗ dẫn sâu `6.0 mm`) |

## SHA-256 Checksums (`v1.3`)
```text
f3875f61178b5bb3826ffce1c7e932bfc54b43a2308356519400a4a33ee37e4a  GOI_IN_3D_V1_DAU_CAM_MOI.zip
f4d7a765e8b6547810f9e840675fe1355db9142a6efc7b03ae46084ff3d29d50  GOI_IN_3D_V2_THAY_VO_GOC.zip
```
