# 协议指令注入测试（本仓库：MES / v2）

## 为何用它

- 比按键、改配置、改被测代码更精确：能直接喂任意数据、精确触发某个动作、回读返回码
- **不改变被测逻辑**：注入只做"触发 + 回码"，被测路径仍是真实路径
- 优先级：**真实触发点 > 协议指令注入 > 改被测代码**。注入用于"参数化喂数据"和"隔离验证某个函数"，不能替代真实入口的端到端结论

## 仓库机制（先读这几处）

| 层 | 文件 | 说明 |
|---|---|---|
| 主机侧命令表 | `prttech_app/scripts/cmds/proto_defs.sh` | `MES_DEFS=( "函数名\|协议类型\|命令参数\|参数说明\|功能描述" ... )`；协议类型 `mes` / `v2get` / `v2set` / `v2getval` / `v2do` / `special` |
| 主机侧手工命令 | `prttech_app/scripts/cmds/mes_cmd.sh` | 多帧序列、特殊帧头、`sleep`/`cp`/`adb pull` 等不能表驱动的命令 |
| 帧构建与发送 | `scripts/cmds/proto_frame.sh`（`mes_frame` / `v2_frame`）、`scripts/cmds/_common.sh`（`zsend` / `send_mes`） | 帧写 `/tmp/z5_mes_hex.txt`；大块载荷放 `/tmp/z5_mes.txt` 由 `send_mes` 流式发送 |
| 设备侧分发 | `prttech_app/src/procotol/prt_mes.c`（`switch (id)`） | 每个 `case PRT_UMS_ID_*` 都是一个可用注入点 |

新增命令按 `scripts/CLAUDE.md` 的注释头契约登记（`### z名` / `# 功能` / `# 用法` / `# 参数` / `# 示例`），`zlist` / `zhelp` 靠它取数。

## 三种钩子形态

### A. 主机侧参数化（最轻，优先）

把既有命令里硬编码的路径/参数变成 `$1`。真实例子（OTA 测试）：

```sh
# TEST-ONLY：原 zmes_set_icc_upgrade 硬编码 /mnt/hgfs/Desktop/Z3_ota_cc_*.bin，
# 本机不存在 → 参数化后即可喂本机编出的包
zmes_set_icc_upgrade_file() {
    echo "$(mes_frame 0x02d6 00)" > /tmp/z5_mes_hex.txt
    sleep 1
    cp "$1" /tmp/z5_mes.txt          # 载荷由 send_mes 流式发送
    send_mes
}
```

### B. 设备侧触发 + 回码（隔离验证某函数）

```c
/* TEST-ONLY：隔离验证标记写入，不改被测逻辑 */
case PRT_UMS_ID_<空闲值>:
    ret = prt_cc_mgr_legacy_marker_sync();   /* 被测函数 */
    prt_mes_ack_int(id, (int)ret);           /* 回读返回码 */
    break;
```

- 命令 id 取协议头里**未实现**的枚举值（如 `prt_mes.h` 的 `PRT_UMS_ID_*`），落地前先确认空缺，避免与在产命令冲突。

### C. 设备侧强制进入某条通道（省去大包重传）

```c
/* TEST-ONLY：已放好 /tmp/ota.zip 时直接投递安装 */
case PRT_UMS_ID_<空闲值>:
    prt_mes_ack_int(id, (int)prt_ota_upgrade_request(NULL, NULL));
    break;
```

## 先找真实入口，再决定是否需要注入

按协议 id 或关键字在协议层 `grep`，顺着 `case` 往下读被调用的 API，常常能直接找到可复用的真实入口。真实例子：

```
zmes_set_icc_upgrade（帧 0x02d6）→ prt_mes.c case PRT_UMS_ID_COLOR_CHECK_WRITE
   → prt_adb_socket_do_upgrade()  → 写 /tmp/ota.zip
   → prt_ota_upgrade_request()    → install_exec()   （本次被测链路）
```

结论：整条 OTA 链路**无需设备侧钩子**，只补了一条主机侧参数化命令。

## 不入库纪律（硬规则）

- 注入代码**不纳入版本管理**：不 `git add`、不提交、不进任何 commit
- 收尾删除用 `git checkout -- <file>`（**先确认 `git diff` 是纯新增**，否则会误伤同文件其它改动）
- 删除后核对：`git status` 干净、`git diff` 无残留半句
- 报告中写明：注入了什么、是否已删除、是否曾进入任何 commit
- 若误提交：单独 revert 或补修复提交并说明，不得把注入留在历史里
- 设备侧注入删除后要**重新编译并推回未注入版本**，避免把钩子留在设备上

## 通道与载荷注意

- 协议通道多为**单客户端阻塞**式：一次用例一条连接、串行执行；`zdump_*` 取日志等命令可能**共用同一条通道**，与协议测试互斥
- 帧与载荷分两个文件：帧 `/tmp/z5_mes_hex.txt`、载荷 `/tmp/z5_mes.txt`；命令之间留 `sleep` 给设备处理时间
- 输出采集要过滤 banner / ANSI 颜色码 / 回车；输出被截断时改用"重定向到文件再读文件"

## 收尾检查清单

- [ ] 主机侧注入命令已删除（或按纪律保留为未入库的本地脚本）
- [ ] 设备侧注入 `case` 已删除，并重新编译推回
- [ ] `git status` / `git diff` 干净，无残留半句
- [ ] 报告与归档文档中关于"钩子"的表述已同步
