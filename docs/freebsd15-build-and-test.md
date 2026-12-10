# FreeBSD 15.1 构建与运行记录

- 日期：2026-12-10
- 测试机：FreeBSD 15.1-RELEASE amd64（VM111，4 vCPU / 8 GiB）
- 工具链：Python 3、JWasm v2.20（本机源码构建）、gmake 4.4.1
- 分支：`freebsd`（基于 `ci`）

## 结论

生成脚本和校验脚本均通过；224 个 MASM 源文件用 JWasm 全部汇编成功。运行依赖 Windows/DOS 环境，未执行。

## 记录

```text
converted 229 snippets into 241 source files
validated 229 snippets -> 241 source files (224 MASM, 17 C++)
al-irvine jwasm OK=224 FAIL=0
```

命令：

```sh
python3 scripts/convert_snippets.py
python3 scripts/validate_sources.py
gmake -C /tmp/jwasm-src -f GccUnix.mak -j4
for f in $(find solutions -name '*.asm'); do
  /tmp/jwasm-src/build/GccUnixR/jwasm -nologo -c \
    -Ithird_party/irvine -Fo/tmp/obj.o "$f"
done
```

## 限制与原因

- 这些是 Kip Irvine 教材的 Windows MASM 解法，部分使用 `INVOKE`、Win32 API、Irvine 库。
- 本次只验证汇编（`-c`），未进行 Windows 链接与运行。