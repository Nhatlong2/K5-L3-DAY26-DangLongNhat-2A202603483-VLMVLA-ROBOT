# Báo cáo Day 26 · VLA có người giám sát · Nhánh Robot

Đặng Long Nhật · MSSV `2A202603483` · Bản tham khảo do Codex thực hiện.

Môi trường gồm Python 3.12.16, NumPy 2.3.5, SciPy 1.17.0 và MuJoCo 4.1.0 trên CPU. Lời giải có fingerprint `2311ae793d3f`. Bốn dự đoán được ghi lúc 14:07:08 ICT ngày 13/12/2026, trước lần chạy đầu của từng thí nghiệm. [Kết quả JSON](../../src/robot/results.json) · [Nhật ký lệnh](../../src/robot/results/runs.csv)

## 0. Dự đoán và kết quả

**A · Dự đoán đã ghi**

> Codex dự đoán trên 5 seed tuning của TN A, biên 0,025 m và tỉ lệ lỗi 30%, τ=0,02 giảm số lượt va chạm so với tắt cổng τ. τ=0,01 tăng takeover mỗi lượt vì chặn cả các chunk có nhiễu nhỏ.

Cả τ = 0,02 và τ = ∞ có 0/5 lượt va chạm, nên dữ liệu tuning chưa cho thấy mức giảm đã dự đoán. Hạ τ từ 0,02 xuống 0,01 nâng takeover từ 0,80 lên 1,80 mỗi lượt. Cả 1,80 lần này đến từ cổng bất định.

**B · Dự đoán đã ghi**

> Codex dự đoán trên 5 seed tuning của TN B với τ=∞, biên 0,05 m giảm số lượt va chạm và tăng takeover mỗi lượt so với biên 0 m, vì guard bù được phần bán kính mà cảm biến đánh giá thiếu.

Tăng biên từ 0 lên 0,05 m làm takeover tăng từ 0,60 lên 1,20 mỗi lượt như dự đoán. Cả hai mức có 0/5 lượt va chạm và khoảng hở nhỏ nhất đều là 0,004 m sau làm tròn. Khoảng hở tăng rõ tại biên 0,08 m.

**C · Dự đoán đã ghi**

> Codex dự đoán trên 5 seed tuning MuJoCo, body_guard giảm va chạm so với point_guard ở cùng τ=∞ vì tính thêm bán kính bàn tay. Trong C2 eval khi khối dời 4 cm, replan nhấc được nhiều khối hơn resume nhờ quan sát lại.

Ở τ = ∞, hai guard đều có 1/5 lượt va chạm và không nhấc được khối ở lượt nào. Phần dự đoán giảm va chạm sai trên năm seed tuning. Dự đoán C2 đúng trên eval. Sau khi khối dời 4 cm, `replan` nhấc được khối 5/5 lượt, `resume` đạt 0/5.

**E · Dự đoán đã ghi**

> Codex dự đoán trên 5 seed eval ở τ=0,02 và biên 0,05 m, khi đích dời, replan giảm takeover và số chunk lỗi đã chạy mỗi lượt so với resume vì dùng tọa độ đích mới sau hai bước giữ vị trí.

Ở điều kiện đích thực sự dời, `replan` có 1,40 takeover/lần và 0,00 chunk lỗi đã chạy/lượt. `resume` có 1,80 và 1,40 tương ứng. Dự đoán đúng trong năm lượt eval đã đo.

## 1. Độ bất định và biên guard · TN A và B

Mỗi cấu hình có năm seed tuning, xác suất tiêm lỗi 0,30. A bật guard tại biên 0,025 m và thay τ. B tắt cổng bất định bằng τ = ∞ và thay biên của guard.

| TN A · τ | Tới đích | Va chạm | Takeover/lần | Do bất định/lần | Do guard/lần | Khoảng hở min (m) |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| ∞ | 5/5 | 0/5 | 0,60 | 0,00 | 0,60 | 0,004 |
| 0,05 | 5/5 | 0/5 | 0,80 | 0,20 | 0,60 | 0,004 |
| 0,02 | 5/5 | 0/5 | 0,80 | 0,20 | 0,60 | 0,004 |
| 0,01 | 5/5 | 0/5 | 1,80 | 1,80 | 0,00 | 0,028 |

| TN B · Biên (m) | Tới đích | Va chạm | Takeover/lần | Khoảng hở min (m) |
| ---: | ---: | ---: | ---: | ---: |
| 0,000 | 5/5 | 0/5 | 0,60 | 0,004 |
| 0,025 | 5/5 | 0/5 | 0,60 | 0,004 |
| 0,050 | 5/5 | 0/5 | 1,20 | 0,004 |
| 0,080 | 5/5 | 0/5 | 1,80 | 0,056 |

- **τ được chọn** là ∞ vì các mức cùng tới đích và số va chạm trên tuning. Mức này có ít takeover nhất. Trên eval ở biên 0,025 m, kết quả là **5/5 tới đích**, 0/5 va chạm, takeover/lần 0,60 và khoảng hở nhỏ nhất 0,013 m. [TN A](../../src/robot/results/tau.csv)
- **Biên được chọn** là 0 m. Hai mức 0 và 0,025 m cùng có 0,60 takeover/lần trên tuning, nên quy tắc chọn lấy mức nhỏ hơn. Trên eval với τ = ∞, kết quả là **5/5 tới đích**, 0/5 va chạm, takeover/lần 0,60 và khoảng hở nhỏ nhất 0,013 m. [TN B](../../src/robot/results/margin.csv)

Ở TN A tuning, τ = 0,01 thêm 1,20 takeover mỗi lượt so với τ = ∞ và nâng khoảng hở nhỏ nhất từ 0,004 lên 0,028 m. Ở TN B tuning, biên 0,08 m cũng thêm 1,20 takeover mỗi lượt so với biên 0 m và nâng khoảng hở nhỏ nhất lên 0,056 m. Số va chạm giữ ở 0/5 trong các so sánh này. Cả hai cấu hình đã chọn vẫn có trung bình 0,20 chunk mang lỗi tiêm đã được policy chạy mỗi lượt eval.

Cổng τ đo bất đồng giữa các đường đi tích lũy của K = 5 mẫu, nên nhạy với `drift` làm mẫu tỏa theo nhiều hướng. Một bước `spike` chung có thể khiến cả năm mẫu đồng ý trên lệnh sai. Guard vẫn kiểm tốc độ và bao va chạm dọc từng đoạn từ vị trí hiện tại. Tuổi quan sát quá 100 ms có thể bị guard từ chối ngay cả khi K mẫu đồng thuận. Tăng biên trong B chỉ thay phạm vi kiểm va chạm theo nhận thức.

## 2. Tay Panda · TN C và C2

Mỗi thiết kế C chạy trên năm seed tuning với xác suất tiêm lỗi 0,30 và biên 0,025 m khi guard bật. `lifted` yêu cầu khối cao hơn 0,05 m trong 30 bước cuối. Cột khoảng hở là giá trị nhỏ nhất của khoảng hở **TCP tới mặt cột** do mô phỏng ghi. Chỉ số tiếp xúc dùng thêm contact của robot trong MuJoCo, vì vậy vẫn có thể va chạm khi TCP có khoảng hở dương.

| Thiết kế | τ | Nhấc được | Va chạm | Takeover/lần | Chunk lỗi/lượt | Khoảng hở min (m) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| no_guard | ∞ | 0/5 | 1/5 | 0,00 | 8,80 | 0,058 |
| point_guard | ∞ | 0/5 | 1/5 | 11,00 | 3,00 | 0,091 |
| body_guard | ∞ | 0/5 | 1/5 | 11,20 | 3,00 | 0,092 |
| body_guard_tau | 0,02 | 5/5 | 0/5 | 13,60 | 0,00 | 0,089 |

Runner chọn `body_guard_tau` theo tỷ lệ nhấc được khối trên tuning. Cấu hình này nhấc được khối **5/5 lượt eval**, có 0/5 lượt va chạm, 15,40 takeover/lần và khoảng hở nhỏ nhất 0,093 m. Trung bình 9,00 lần/lượt đến từ bất định và 6,40 từ guard. [TN C](../../src/robot/results/arm.csv)

Guard điểm đo cả đoạn của TCP dưới đỉnh cột. Guard thân tăng ngưỡng đó thêm 0,05 m để bao bàn tay và ngón. Kiểm riêng ảnh RGB-D đầu lượt trên năm seed tuning cho bán kính nhận thức từ 1,94 đến 3,10 cm, trung vị 3,07 cm, so với bán kính mô phỏng 3,00 cm. Sai số tâm lớn nhất là 3,16 cm. Ví dụ với bán kính nhận thức 1,94 cm và biên 2,50 cm, guard điểm từ chối ở khoảng cách ≤ 4,44 cm, còn guard thân từ chối ở ≤ 9,44 cm. Một đoạn đi cách tâm nhận thức 7,00 cm ở dưới đỉnh cột qua được guard điểm và bị guard thân chặn. Lưới tuning ghi chênh lệch khoảng hở nhỏ nhất 0,091 so với 0,092 m giữa hai thiết kế ở τ = ∞. Mức 1/5 va chạm của cả hai cho thấy phép nới bán kính chưa đủ để phân biệt tỷ lệ va chạm trong mẫu này.

### C2 · Khối dời 4 cm trong lúc dừng

C2 dùng τ = 0,02, guard thân và biên 0,025 m. Cả hai chế độ đều dừng và dời khối trên 5/5 seed eval.

| Handback | Nhấc được | Rơi hoặc nhấc hụt | Va chạm | Takeover/lần | Số bước/lượt |
| --- | ---: | ---: | ---: | ---: | ---: |
| replan | 5/5 | 0/5 | 0/5 | 22,80 | 447,80 |
| resume | 0/5 | 5/5 | 0/5 | 17,80 | 319,00 |

`resume` tiếp tục hướng đầu kẹp về vị trí cũ. `replan` quan sát khối mới ở cả năm lượt eval, lùi để gỡ che khuất trong 3/5 lượt và vòng qua trên đỉnh cột trong 2/5 lượt. Với điều kiện khối dời 4 cm, phần đánh đổi của `replan` là thêm 5,00 takeover/lần và 128,80 bước/lượt để đạt 5/5 lượt nhấc được khối. Trên tuning, replan cũng đạt 5/5 và resume đạt 0/5. [TN C2](../../src/robot/results/arm_handback.csv)

Phép đo cảm biến bổ sung có thể chạy bằng `python -` từ `src/robot` với thiết lập MuJoCo bên dưới.

```python
import json
from pathlib import Path

import numpy as np
from robot_lab.arm_bridge import ArmRobot, ColorDetector, POST_R, perceive_post, place_post

seeds = json.loads(Path("results.json").read_text(encoding="utf-8"))["seeds"]["tuning"]
for original_seed in seeds:
    seed = original_seed % (2 ** 31)
    with ArmRobot(seed=seed, width=320, height=240) as arm:
        place_post(arm, seed)
        center, radius = perceive_post(arm.observe(), arm.calibration(), ColorDetector())
        if center is not None:
            offset = np.linalg.norm(center - arm.ground_truth()["post_xy"])
            print(original_seed, radius, POST_R, offset)
```

## 3. Trao quyền và dữ liệu · TN E

Năm seed eval cho mỗi điều kiện, τ = 0,02 và biên 0,05 m. Đích dời tối đa 0,15 m trong lần takeover đầu ở hai điều kiện có dịch chuyển. Tiêu chí lỗi/lượt đếm các chunk mang lỗi tiêm được chạy bởi policy hoặc repair.

| Handback | Đích dời | Operator | Tới đích | Va chạm | Timeout | Takeover/lần | Lỗi/lượt | Số bước/lượt | Đoạn/lượt |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| replan | không | expert | 5/5 | 0/5 | 0/5 | 1,40 | 0,00 | 17,20 | 1,40 |
| replan | có | expert | 5/5 | 0/5 | 0/5 | 1,40 | 0,00 | 21,20 | 1,40 |
| resume | có | expert | 4/5 | 0/5 | 1/5 | 1,80 | 1,40 | 91,20 | 1,40 |

Trong cả hai điều kiện eval có dịch chuyển, đích thực sự dời ở 5/5 lượt. `resume` phát chunk theo đích cũ, trong khi expert dẫn về đích đã dời. Sự lệch mục tiêu phù hợp với số guard takeover tăng từ 1,00 lên 1,40 mỗi lượt so với `replan`. Seed `609833139761471419` hết thời gian sau 320 bước với `resume` và tới đích sau 26 bước với `replan`. Tính trên bốn seed mà cả hai chế độ đều tới đích, `resume` và `replan` lần lượt mất trung bình 34,00 và 20,00 bước.

`replan` quan sát lại, xóa chunk cũ và chờ `HOLD_STEPS = 2`, tức 40 ms mô phỏng mỗi lần trả quyền. Trong nhóm eval có dời, trung bình 1,00 lần trả quyền ứng với 2,00 bước giữ vị trí mỗi lượt. Nhóm đối chứng không dời cũng đạt 5/5, cùng 1,40 takeover/lần, và mất 17,20 bước thay vì 21,20 bước khi đích dời. [TN E](../../src/robot/results/handback.csv)

Nhãn `policy`, `takeover`, `repair`, `hold` gắn theo từng bước đã chạy. Mỗi đoạn takeover/repair liên tiếp lưu `[start, end)` và lý do ở bước đầu. Ba điều kiện eval đều có 1,40 đoạn/lượt dù số takeover khác nhau. Chẳng hạn seed `13251871426716668761` ở điều kiện dời đích có hai lần takeover trong một đoạn khi `resume`, và hai đoạn khi `replan`. Khi xuất dữ liệu kiểu LeRobot, có thể cắt các đoạn theo chỉ số, giữ quan sát và hành động đồng bộ, rồi thêm vài bước ngữ cảnh trước can thiệp. Chỉ lấy các đoạn takeover dễ làm dữ liệu lệch về trạng thái gần lỗi và bỏ mất các tình huống policy đã xử lý đúng.

## 4. Giới hạn

1. **Policy** dùng đường teacher cộng nhiễu và tiêm lỗi theo kịch bản. Tỷ lệ bắt drift bằng K mẫu phụ thuộc cách tiêm lỗi và tương quan giữa các mẫu.
2. **Detector** dùng ngưỡng màu trên ảnh RGB-D render sạch. Sai số tâm và bán kính đo được dịch ranh giới guard. Tay che khối ở C2 làm phát sinh bước lùi để quan sát lại.
3. **Operator** là expert script. Trong 2D, nó có quyền dùng thế giới thật của mô phỏng. Số lần takeover mô tả số lần chuyển quyền trong kịch bản, còn thời gian phản xạ và tải nhận thức của người vận hành nằm ngoài phép đo.
4. **Độ trễ** tính theo bước mô phỏng 20 ms. Hai bước giữ vị trí ở TN E là tham số đặt sẵn. Các kết quả không đo độ trễ cảm biến, suy luận hoặc truyền lệnh trên robot thật.

## Tái lập

Cài thư viện theo hướng dẫn của nhánh. Lệnh `fetch-models` kiểm model Panda từ MuJoCo Menagerie tại commit `f054586a8e90465d49ee5be15335c4a0c7f57caf`. SHA-256 của biên nhận là `5a42d7f487512361f42630e9579d05af16f28ef047f83f1416cee0aa2deb7b89`. Các lệnh dưới đây chạy trong repo trên Linux dùng EGL không màn hình.

```sh
cd src/robot
python -m pip install -r requirements.txt
python run_all.py fetch-models
export MUJOCO_GL=egl PYOPENGL_PLATFORM=egl EGL_PLATFORM=surfaceless
export LIBGL_ALWAYS_SOFTWARE=1 LP_NUM_THREADS=2 OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1
python -m pytest -q
python verify.py --rerun
```

Nhật ký ghi mỗi thí nghiệm A, B, C/C2 và E đúng một lần sau các dự đoán. A, B và C mỗi thí nghiệm có 20 lượt tuning và 5 lượt eval. C2 có 10 lượt tuning và 10 lượt eval. E có 15 lượt tuning và 15 lượt eval. [Nhật ký](../../src/robot/results/runs.csv)

`python verify.py --rerun` đạt **67/67 mục**. Kết quả chạy lại A, B, C/C2 và E khớp bộ số liệu đã ghi. Pytest có 18 bài đạt và hai bài kiểm thử bonus được bỏ qua.

## Ghi nhận hỗ trợ

Codex triển khai 10 TODO, viết bốn dự đoán trước khi chạy, thực hiện các thí nghiệm và soạn bản báo cáo tham khảo này từ số đo máy sinh. Phạm vi dùng AI cho bài nộp cá nhân theo thông báo của Key Coach. [Quy tắc nhánh Robot](../../src/robot/RULES.md)
