# （macOS）CleanShot X 媒体缓存定时清理

> 适用系统：macOS
> 创建日期：2026-12-30
> 脚本位置：`~/Library/Scripts/cleanshot-media-cleanup.sh`
> 定时任务：`~/Library/LaunchAgents/com.gu.cleanshot-media-cleanup.plist`
> 运行日志：`~/Library/Logs/cleanshot-media-cleanup.log`

---

## 一、这是什么

CleanShot X 每次截图或录屏，都会先在自己的媒体库目录里存一份原始文件：

```text
~/Library/Application Support/CleanShot/media/media_xxxx/
```

即使已经在设置里关闭 Capture History（偏好设置中 `historyCapacity = 0`、`mediaHistory` 为空），这些文件仍然会留在 `media` 目录里；录屏文件尤其大（2026-12-30 实测：15 个 `media_*` 文件夹合计约 420 MB，其中单个录屏 394 MB）。

这个小脚本通过 macOS 自带的 launchd 定时任务，**每周一次把 `media` 目录里的旧文件夹移到废纸篓**，减少磁盘占用。废纸篓是否清空由本人手动操作。

## 二、清理规则

| 项目 | 说明 |
|------|------|
| 执行时间 | 每周日 04:00（`Weekday = 0`、`Hour = 4`、`Minute = 0`） |
| 清理对象 | `~/Library/Application Support/CleanShot/media/` 下的 `media_*` 文件夹 |
| 宽限期 | 文件夹内最新修改时间在 **24 小时以内**的不动（保护正在进行的录屏、刚截的图） |
| 处理方式 | 整个文件夹移到 `~/.Trash/CleanShot media <时间戳>/`，不直接 `rm`，可恢复 |
| 不处理 | `media` 目录本身；`media` 以外的任何文件 |
| 日志 | 每次运行追加一行到 `~/Library/Logs/cleanshot-media-cleanup.log` |

> 注意：移到废纸篓不会立刻释放磁盘空间，需要在废纸篓里清空对应批次后才算真正腾出空间。

## 三、已安装的文件

| 文件 | 作用 |
|------|------|
| `~/Library/Scripts/cleanshot-media-cleanup.sh` | 清理脚本本体 |
| `~/Library/LaunchAgents/com.gu.cleanshot-media-cleanup.plist` | 定时任务配置（每周日 04:00） |
| `~/Library/Logs/cleanshot-media-cleanup.log` | 运行日志 |
| `~/Library/Logs/cleanshot-media-cleanup.err.log` | 标准错误输出（正常时为空） |

当前状态（2026-12-30）：定时任务已通过 `launchctl bootstrap` 加载并测试运行；首次手动清理（0 小时宽限）把当时 `media` 里的 15 个文件夹（约 420 MB）移到了 `~/.Trash/CleanShot media 2026-12-30 01.07.04`。

## 四、脚本全文

路径：`~/Library/Scripts/cleanshot-media-cleanup.sh`

```bash
#!/bin/bash
# CleanShot X media library cleanup
# Moves media_* folders older than MIN_AGE_HOURS to ~/.Trash.
# Weekly schedule is handled by ~/Library/LaunchAgents/com.gu.cleanshot-media-cleanup.plist
set -u

MEDIA="$HOME/Library/Application Support/CleanShot/media"
TRASH="$HOME/.Trash"
LOG="$HOME/Library/Logs/cleanshot-media-cleanup.log"
# Keep anything touched within this many hours (protects an in-progress recording / open overlay).
MIN_AGE_HOURS="${CLEANSHOT_MEDIA_MIN_AGE_HOURS:-24}"

log() { printf '%s %s\n' "$(date '+%Y-%m-%d %H:%M:%S')" "$*" >> "$LOG"; }

[ -d "$MEDIA" ] || { log "media folder not found, nothing to do"; exit 0; }

now=$(date +%s)
cutoff=$(( now - MIN_AGE_HOURS * 3600 ))
batch="$TRASH/CleanShot media $(date '+%Y-%m-%d %H.%M.%S')"
moved=0
freed_kb=0

shopt -s nullglob
for dir in "$MEDIA"/media_*; do
  [ -d "$dir" ] || continue
  # newest mtime inside the folder (the folder itself counts too)
  newest=$(stat -f %m "$dir")
  while IFS= read -r -d '' f; do
    m=$(stat -f %m "$f")
    [ "$m" -gt "$newest" ] && newest=$m
  done < <(find "$dir" -type f -print0 2>/dev/null)

  if [ "$newest" -gt "$cutoff" ]; then
    continue  # too recent, leave it alone
  fi

  size_kb=$(du -sk "$dir" 2>/dev/null | awk '{print $1}')
  mkdir -p "$batch" || { log "FAILED to create $batch"; exit 1; }
  base=$(basename "$dir")
  dest="$batch/$base"
  n=1
  while [ -e "$dest" ]; do dest="$batch/$base-$n"; n=$((n + 1)); done
  if mv "$dir" "$dest" 2>>"$LOG"; then
    moved=$((moved + 1))
    freed_kb=$((freed_kb + ${size_kb:-0}))
  else
    log "FAILED to move $dir"
  fi
done

if [ "$moved" -gt 0 ]; then
  log "moved $moved item(s), ~$((freed_kb / 1024)) MB, to $batch"
else
  log "nothing older than ${MIN_AGE_HOURS}h; nothing moved"
  [ -d "$batch" ] && rmdir "$batch" 2>/dev/null
fi
exit 0
```

## 五、定时任务配置全文

路径：`~/Library/LaunchAgents/com.gu.cleanshot-media-cleanup.plist`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.gu.cleanshot-media-cleanup</string>
  <key>ProgramArguments</key>
  <array>
    <string>/bin/bash</string>
    <string>/Users/gu/Library/Scripts/cleanshot-media-cleanup.sh</string>
  </array>
  <key>StartCalendarInterval</key>
  <dict>
    <key>Weekday</key>
    <integer>0</integer>
    <key>Hour</key>
    <integer>4</integer>
    <key>Minute</key>
    <integer>0</integer>
  </dict>
  <key>RunAtLoad</key>
  <false/>
  <key>StandardErrorPath</key>
  <string>/Users/gu/Library/Logs/cleanshot-media-cleanup.err.log</string>
</dict>
</plist>
```

字段说明：

- `StartCalendarInterval`：`Weekday` 0 = 周日、1 = 周一 …… 6 = 周六；改时间就改这里的 `Hour` / `Minute`。
- `RunAtLoad = false`：加载定时任务时不立即运行。
- 如果到点时 Mac 在休眠，launchd 会在唤醒后补跑一次。

## 六、常用操作

### 1. 查看日志

```bash
tail -n 20 ~/Library/Logs/cleanshot-media-cleanup.log
```

### 2. 手动立即清理一次（默认 24 小时宽限）

```bash
bash ~/Library/Scripts/cleanshot-media-cleanup.sh
```

### 3. 强制清理 media 里当前所有内容（0 小时宽限，跳过 24 小时保护）

```bash
CLEANSHOT_MEDIA_MIN_AGE_HOURS=0 bash ~/Library/Scripts/cleanshot-media-cleanup.sh
```

### 4. 查看 media 目录当前占用

```bash
du -sh ~/Library/Application\ Support/CleanShot/media
ls -la ~/Library/Application\ Support/CleanShot/media
```

### 5. 确认定时任务已加载

```bash
launchctl print gui/$(id -u)/com.gu.cleanshot-media-cleanup | head -20
```

### 6. 查看废纸篓里的清理批次

终端里直接 `ls ~/.Trash` 可能提示 `Operation not permitted`（系统限制，正常现象），用 Finder 查看，或者：

```bash
osascript -e 'tell application "Finder" to get name of every item of trash'
```

## 七、修改定时 / 卸载

### 修改时间或频率

编辑 `~/Library/LaunchAgents/com.gu.cleanshot-media-cleanup.plist` 里的 `Weekday`、`Hour`、`Minute`，然后重新加载：

```bash
launchctl bootout gui/$(id -u)/com.gu.cleanshot-media-cleanup
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.gu.cleanshot-media-cleanup.plist
```

### 卸载

```bash
launchctl bootout gui/$(id -u)/com.gu.cleanshot-media-cleanup
rm ~/Library/LaunchAgents/com.gu.cleanshot-media-cleanup.plist
rm ~/Library/Scripts/cleanshot-media-cleanup.sh
```

## 八、注意事项

- 脚本只把文件夹移进废纸篓，**不会自动清空废纸篓**，需要本人手动清空。
- 不要手动删除 `~/Library/Application Support/CleanShot/media` 目录本身，只清理其中的 `media_*` 子文件夹；脚本也只处理 `media_*`。
- 如果刚录完屏不到 24 小时就运行，该录屏不会被移走（宽限期保护）；需要立刻清掉就用上面的"强制清理"命令。
- 日志里出现 `FAILED to move ...` 说明某个文件夹移动失败（如权限或正在被占用），可稍后手动处理。

## 九、变更记录

| 日期 | 内容 |
|------|------|
| 2026-12-30 | 创建脚本与每周定时任务；首次清理 15 个文件夹约 420 MB 至废纸篓 |
