# 📘 CS 340 – Operating Systems Notes

## 🔹 Chapter 1 Recap – What is an OS?

### From **User’s POV**

- OS = **Interface** between user & computer.
- Provides **GUI/CLI**, runs apps, manages files.
- 👉 Example: Opening browser, saving a file, plugging in USB.  
  ✅ **Summary** → OS = Easy-to-use **interface**.

### From **System’s POV**

- OS = **Resource Manager**.
- Controls CPU, memory, storage, I/O devices.
- Ensures **efficiency, fairness, security**.
- 👉 Example: Deciding CPU scheduling & memory allocation.  
  ✅ **Summary** → OS = Efficient **manager** of resources.

---

## 🔹 Chapter 2 – OS Services & Implementation

### 🛠 Core Services Provided by OS

1. **Program Execution** → load, run, manage, terminate.
2. **File System Management** → create/read/write, dirs, permissions.
3. **Memory Management** → allocation, deallocation, virtual memory.
4. **Process Management** → scheduling, IPC, sync, deadlock handling.
5. **I/O System** → device drivers, buffering, spooling.
6. **Security & Protection** → authentication, access control.
7. **Networking** → sockets, communication.
8. **Error Detection** → monitoring, logging, recovery.
9. **User Interface** → CLI (shell) / GUI (desktop).

---

### 🧑‍💻 Kernel (Heart of OS)

- Kernel = **implementation of OS services**.
- Provides **interfaces** for programs to use system resources.
- OS diagram → **blue part = Kernel**.

---

### 📞 System Calls Layer

- Special **functions** to request OS services.
- One task may require **multiple system calls**.

**Parameter passing methods:**

- **Registers** (fast, ≤5 params).
- **Memory Block/Table** (slower, must pass address).
- **Stack** (good for recursion).

👉 Example: **Copying a file** = multiple system calls.

---

### 🔗 API (Application Programming Interface)

- Easier way for programs to request OS services.
- Major APIs:
  - **Win32 API** (Windows)
  - **Java API (JVM)**
  - **POSIX API** (Linux/Mac)

➡️ APIs internally make **system calls**.  
👉 Example: `printf()` uses API → API makes system call → OS executes.

---

### 📊 Diagram – API vs System Call

    [ User Program ]

|
v
[ API Call ]
|
v
[ System Call Interface ]
|
v
[ Kernel ]
|
v
[ Hardware ]

---

### 💾 Classic Systems

- **MS-DOS** → Single tasking (new process overwrites old one).
- **UNIX** → Two separable parts, CLI focus.

---

### 🌱 Process Creation – `fork()`

- **fork()** → Creates duplicate process.
- Memory layout: `stack | heap | data | binary`.
- Usually followed by **exec()** to replace process.
- `&&` → run process in background.
- Each terminal has own interpreter.

---

### ⚙️ System Utilities

- Tools that provide OS services without coding.
- Example: **File Explorer** (manages files).

---

### 🏗 OS Design Approaches

- **Layered Approach** →  
  +-------------------+ Layer N → User Programs
  | User Layer |
  +-------------------+
  | OS Services |
  +-------------------+
  | Kernel |
  +-------------------+
  | Hardware (L0) |
  +-------------------+

- **Microkernel** → Only keep _core functions_ in kernel.

  - Smaller, easier to manage, more secure.
  - ❓ Midterm Q: **Core function of Microkernel?**

- **Solaris Modular Approach** → Services in modules.
- **Hybrid Systems** → Combine monolithic & microkernel features.

---

✅ **Study Tip**:

- Remember **POV definitions** (User = Interface, System = Resource Manager).
- Be clear on **System Call methods** & **APIs**.
- Mark **Microkernel core functions** → high-probability exam Q.
