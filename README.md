# System MRI

[![CI](https://github.com/DtronicE/system_mri/actions/workflows/ci.yml/badge.svg)](https://github.com/DtronicE/system_mri/actions/workflows/ci.yml)

X-ray vision for Linux processes. Point mri at any PID to see memory layout, open files, sockets, threads, live syscalls, and CPU counters - each paired with a plain-English note on where Linux gets that data.

Built as a learning-first Linux observability tool from scratch (see docs/CLEAN_ROOM.md), system_mri brings six classic inspection angles into one terminal UI:

- Overview and Picker (htop): /proc/<pid>/{stat,status,io}
- Memory (pmap): /proc/<pid>/smaps
- Files (lsof): /proc/<pid>/fd, fdinfo
- Network (netstat / ss): /proc/<pid>/net/* joined by socket inode
- Syscalls (strace): ptrace(2) + PTRACE_GET_SYSCALL_INFO
- Perf (perf stat): perf_event_open(2) + /proc/<tid>/syscall

## Install (No Rust Required)

Requires Linux (kernel 5.3+ recommended).

    curl -fsSL https://github.com/DtronicE/system_mri/releases/latest/download/mri-linux-x86_64 -o mri
    chmod +x mri
    sudo mv mri /usr/local/bin/mri

## Install With Cargo

    cargo install --git https://github.com/DtronicE/system_mri

## Run

    mri
    mri 1234
    mri --dump 1234

## Permissions

- Your own processes work out of the box.
- Other users processes may hide fd, io, smaps, and syscall data unless run with sudo.
- Syscall tracing (ptrace) may require sudo or: sudo sysctl -w kernel.yama.ptrace_scope=0
- CPU counters (perf) may require sudo or lowering kernel.perf_event_paranoid.

## Contributing

See CONTRIBUTING.md and docs/CLEAN_ROOM.md. Good starter tasks include an aarch64 syscall table in src/syscalls.rs, decoding sockaddr arguments for connect/bind, human-readable mmap flags, or a /proc/<pid>/limits tab with a primer in src/explain.rs.

## License

MIT