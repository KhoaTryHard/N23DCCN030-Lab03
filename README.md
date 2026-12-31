# Bài thực hành 03 – Logical Clock Simulator

## 1. Thông tin sinh viên

- Trường: Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh
- Khoa: Công nghệ Thông tin 2
- Học phần: INT1405 – Hệ thống Phân tán
- Họ và tên: Nguyễn Đăng Khoa
- Mã sinh viên: N23DCCN030
- Lớp: D23CQCNPM01-N
- Email: n23dccn030@student.ptithcm.edu.vn

## 2. Mô tả bài tập

### Bài tập thuộc chương

**Lecture 03 – Time, Physical Clocks, and Clock Synchronization**

Nguồn đề: slide 52–54 của bài giảng và dòng Lecture 03 trong bảng Group 1 - Attendance Labs.

### Đề bài như đã giao

| Mục | Nội dung trong bảng bài tập |
|---|---|
| Lab Assignment Title | Logical Clock Simulator |
| Language / Stack | Python 3, Java, or Go (Threads + Queues) |
| Architecture & Core Technical Task | 3 concurrent thread processes (P0, P1, P2) communicating via thread-safe queues with Lamport & Vector clocks. |
| Key Deliverables | Executable source code, event execution log showing Lamport/Vector updates & conflicts. |
| Grading Rubric | • Lamport Clock Update Mechanics (25%): Correct max() and increment handling on local, send, and receive events.<br>• Vector Clock Merge Logic (35%): Correct component-wise max merge across size-3 integer arrays.<br>• Concurrency Conflict Detection (20%): Accurate evaluation of vector concurrency operator (\|\|) and conflict logging.<br>• Code Quality & Logging Transparency (20%): Clean multi-threaded synchronization and detailed output traces. |

Nội dung trên slide:

> **Programming Lab — Logical Clock Simulator**
>
> **Lab Objectives & Setup**
>
> - Programming Language: Python 3, Java, or Go.
> - Architecture: Implement 3 concurrent thread processes (P0, P1, P2) communicating via thread-safe queues.
> - Clock Data Structures:
>   1. Scalar integer counter for Lamport clocks.
>   2. Integer array of size 3 for Vector clocks.
>
> **Simulator Event Loop Requirements**
>
> - Random Event Generator: Each thread randomly executes:
>   1. Internal local compute event (increments local clock).
>   2. Message send event (piggybacks vector timestamp, pushes to target queue).
>   3. Message receive event (pops queue, performs component-wise max merge).
> - Concurrency Detection: Automated Log when received vector clock is concurrently conflict with local vector clock.
>
> **Implementation Requirements**
>
> - Specification: Thread architecture diagram showing 3 worker threads with input/output queue pipes and internal clock state registers.
> - Thread synchronization MUST use **message-passing queues** rather than shared global memory variables to reflect distributed systems constraints.
>
> **Slide 54 – Expected Output Log Format**
>
> ```text
> [P0] LOCAL EVENT   | Lamport: 1 | Vector: [1, 0, 0]
> [P0] SEND MSG to P1| Lamport: 2 | Vector: [2, 0, 0]
> [P1] RECV MSG fr P0| Lamport: 3 | Vector: [2, 1, 0]
> [P2] LOCAL EVENT   | Lamport: 1 | Vector: [0, 0, 1]
> [P2] CONFLICT DETECTED with P1! Vector [0,0,1] || [2,1,0]
> ```
>
> **Slide 54 – Grading Rubric Breakdown**
>
> - Lamport Clock Update Mechanics (25%): Correct max() and increment handling.
> - Vector Clock Merge Logic (35%): Correct component-wise max merge.
> - Concurrency Conflict Detection (20%): Accurate evaluation of vector concurrency operator (||). Automated concurrency conflict detection logging.
> - Code Quality & Logging Transparency (20%): Clean multi-threaded synchronization and detailed output traces.

### Yêu cầu bằng tiếng Việt

Mô phỏng ba tiến trình P0, P1, P2 bằng ba luồng chạy đồng thời, trao đổi qua hàng đợi an toàn luồng. Mỗi tiến trình có một bộ đếm Lamport và một mảng ba số nguyên cho đồng hồ vector.

1. Mỗi luồng chọn ngẫu nhiên một trong ba việc: sự kiện nội bộ, gửi tin kèm vector, nhận tin và gộp max từng thành phần.
2. Tự động ghi log khi vector nhận được đồng thời (xung đột) với vector cục bộ.
3. Có sơ đồ kiến trúc luồng gồm ba worker, hàng đợi vào/ra và thanh ghi đồng hồ.
4. Đồng bộ bằng hàng đợi thông điệp, không dùng biến toàn cục chia sẻ.

Sản phẩm cần nộp gồm mã nguồn chạy được và log sự kiện thể hiện các lần cập nhật Lamport, vector và xung đột.

### Đối chiếu yêu cầu

| Yêu cầu | Vị trí trong repo |
|---|---|
| Ba luồng, hàng đợi, bộ sinh sự kiện ngẫu nhiên | [simulator.py](logical_clock_simulator/simulator.py) |
| Quy tắc Lamport, vector, phép so sánh \|\| | [core.py](logical_clock_simulator/core.py) |
| Sơ đồ kiến trúc luồng | Mục 3 |
| Log theo định dạng slide 54 | [events.log](evidence/events.log), [ảnh](screenshots/clock.png) |
| Log chạy ngẫu nhiên | [random-run](evidence/random-run/events.log), [ảnh](screenshots/random.png) |

## 3. Cách thực hiện

```text
              Simulator (bộ điều phối)
        │ lệnh         │ lệnh         │ lệnh
        ▼              ▼              ▼
  command_queue 0  command_queue 1  command_queue 2      hàng đợi vào
        │              │              │
 ┌──────▼──────┐┌──────▼──────┐┌──────▼──────┐
 │  Worker P0  ││  Worker P1  ││  Worker P2  │          3 luồng
 │ Lamport  L0 ││ Lamport  L1 ││ Lamport  L2 │          thanh ghi đồng hồ
 │ Vector V0[3]││ Vector V1[3]││ Vector V2[3]│          riêng từng luồng
 └──▲───────┬──┘└──▲───────┬──┘└──▲───────┬──┘
    │       │      │       │      │       │
  inbox 0   │    inbox 1   │    inbox 2   │              hàng đợi thông điệp
  (tin từ P1, P2) (từ P0, P2)   (từ P0, P1)│
            ▼              ▼              ▼
            └──────► output_queue ◄───────┘              hàng đợi ra
                          │
                          ▼
             events.log · events.jsonl · summary.json
```

Các luồng chỉ trao đổi qua `queue.Queue`, không đọc hay ghi đồng hồ của nhau.

| Sự kiện | Lamport | Vector (tại tiến trình i) |
|---|---|---|
| Nội bộ, gửi | L = L + 1 | V[i] = V[i] + 1 |
| Nhận tin có (Lm, Vm) | L = max(L, Lm) + 1 | V = max(V, Vm) từng thành phần, rồi V[i] = V[i] + 1 |

Trước khi gộp, tiến trình so sánh vector cục bộ với vector nhận được. Nếu mỗi vector đều có ít nhất một thành phần lớn hơn vector kia thì hai vector đồng thời (`||`) và chương trình ghi `CONFLICT DETECTED`.

[Báo cáo PDF](report/BaoCao_Lab03_N23DCCN030.pdf)

## 4. Hướng dẫn cài đặt và chạy chương trình

Dùng Python 3.12, không cần cài thêm thư viện. Mở PowerShell tại thư mục gốc của bài.

Kịch bản cố định theo slide 54:

```powershell
py -3.12 -m logical_clock_simulator --mode demo --output-dir output-demo
```

Mỗi luồng tự sinh sự kiện ngẫu nhiên:

```powershell
py -3.12 -m logical_clock_simulator --mode random --seed 30 --steps 8 --output-dir output-random
```

`--seed` cố định lựa chọn của từng luồng. Thứ tự các luồng xen kẽ do hệ điều hành quyết định nên log có thể khác giữa các lần chạy.

## 5. Kết quả thực hiện

**Kịch bản cố định.** P2 có vector [0, 0, 1] khi nhận [2, 2, 0] từ P1 nên chương trình báo xung đột. Sau khi nhận, P2 có Lamport bằng 5 và vector [2, 2, 2].

Slide 54 ghi vector của P1 là [2, 1, 0]. Ở đây là [2, 2, 0] vì gửi tin cũng là một sự kiện, P1 phải tăng thành phần của mình trước khi gửi.

![Sáu sự kiện và lần phát hiện xung đột tại P2](screenshots/clock.png)

**Chạy ngẫu nhiên.** Có 26 sự kiện: 10 nội bộ, 7 gửi, 7 nhận và 2 lần nhận khi hàng đợi rỗng. Cả 7 lần nhận đều là xung đột, vì trước khi nhận, tiến trình đã có sự kiện riêng mà bên gửi chưa biết.

![Log của ba luồng chạy ngẫu nhiên](screenshots/random.png)

## 6. Kiểm thử

```powershell
py -3.12 -m unittest discover -s tests -v
```

11/11 kiểm thử đạt. Một ca chạy 10 seed, mỗi luồng 100 bước, và kiểm tra quy tắc cập nhật trên từng sự kiện.
