---
name: wechat-send-message
description: 通过键盘快捷键给微信联系人发送消息。触发条件：(1) 用户要求给微信联系人发消息 (2) 使用微信自动化 (3) 需要通过命令行控制微信
---

# WeChat 发送消息

> 坐标不要写死。优先用**当前微信窗口几何**按比例计算输入框点击点；如果微信全屏/最大化，这也等价于屏幕比例。

## 快速开始

```bash
# 0. 激活微信窗口（尽量不用点左上角，避免误触“+ Add Contacts”）
# 尝试通过窗口标题激活；失败再点聊天区域的安全空白处。
xdotool search --onlyvisible --name 'WeChat|微信|Weixin' windowactivate --sync windowraise || true
# 安全点击：聊天区域中部（避免搜索框和“+”按钮）
xdotool mousemove 900 350 click 1 && sleep 0.2
# 保险：关闭可能弹出的 Add Contacts/菜单
DISPLAY=:0 xte "key Escape" && sleep 0.1

# 1. 调出搜索框
DISPLAY=:0 xte "keydown Control_L" "key f" "keyup Control_L" && sleep 0.3

# 2. 输入联系人名字（建议拼音或备注名）
xdotool type "xiongzhuangmao" && sleep 0.3

# 3. 下箭头选中第一条结果（更稳）
DISPLAY=:0 xte "key Down" && sleep 0.2

# 4. Enter 打开聊天
DISPLAY=:0 xte "key Return" && sleep 0.6

# 5. 点击输入框拿焦点（用窗口几何按比例算坐标，更稳）
WIN=$(xdotool getactivewindow)
read X0 Y0 W H < <(xdotool getwindowgeometry --shell "$WIN" | awk -F= '/^(X|Y|WIDTH|HEIGHT)=/{print $2}' | xargs)
# 输入框点击点：x=50%，y=90%（可调 88~93）
X=$((X0 + W/2))
Y=$((Y0 + H*90/100))
xdotool mousemove $X $Y click 1 && sleep 0.2

# 6. 输入消息并发送（中文需切换输入法；英文可直接发）
xdotool type "Hello" && sleep 0.2
DISPLAY=:0 xte "key Return"
```

## 完整流程（带防呆校验）

1. **激活窗口**：优先用 `xdotool ... windowactivate --sync windowraise` 激活；如果要点击，点聊天区域中部空白处，避免左上角搜索框和“+”
2. `Ctrl+F` → 打开搜索框
3. 输入联系人/群名称（建议拼音/备注名）
4. `Down` → 选中搜索结果里的目标联系人/群（更稳）
5. `Enter` → 打开聊天窗口
6. **防呆：校验当前聊天是否正确（强烈建议）**
   - 读取窗口标题：`xdotool getactivewindow getwindowname`
   - 确认标题包含目标名称关键词（例如：`博君后援会` / `熊状猫`）。
   - 如果不匹配：不要发送；返回第 2 步重新搜索/选择。
   - （更保险）发送前先截一张窗口图让人确认，再回车发送。
7. 点击底部输入框确保焦点在输入框（推荐用窗口几何按比例计算点击点：x=50%，y=90%）
8. （可选）`Escape` → 仅在搜索下拉/侧边菜单/弹窗抢焦点时按一下关闭
9. `xdotool type "消息内容"` → 输入消息（中文需系统已切到中文输入法）
10. `Enter` → 发送消息

## 前置条件

- 微信已打开并登录
- 需要先激活微信窗口（点击一下）才能接收键盘快捷键

## 注意事项

- **Enter 键**：既是“确认打开聊天”也是“发送消息”，非常方便。
- **搜索后直接 Enter 可能进错页面**：某些 UI 状态下，搜索后 `Enter` 会打开“Official Accounts”等默认项。更稳做法：搜索后先按 `Down` 选中结果，再 `Enter`。
- **一定要点输入框拿到焦点**：进入聊天后，键盘焦点可能不在底部输入框，导致 `xdotool type`/粘贴都“看起来没生效”。建议固定点击输入框再输入。
- **避免误触 Add Contacts**：不要点击左上角搜索框附近（尤其“+”按钮）。
- **中文输入**：`xte` 不支持直接输入中文；使用 `xdotool type` 时需系统已切到中文输入法。
- **坐标是分辨率/窗口布局相关的**：不要写死 (700,700)。推荐按当前**微信窗口几何**计算：`x = 50%`, `y = 90%`（y 可在 88%~93% 微调）。
- **快速取坐标**：把鼠标移到目标位置后运行 `xdotool getmouselocation --shell`。
- **快速取窗口几何**：`xdotool getactivewindow getwindowgeometry --shell`。

## 常见问题

- **发错群/发错人（最常见）**：缺少“防呆校验”。务必在发送前用 `xdotool getactivewindow getwindowname` 确认窗口标题包含目标关键词；不匹配就不要发。
- **进入了 Official Accounts/别的页面**：说明 `Enter` 没有选中搜索结果。先按 `Down` 让目标联系人高亮，再 `Enter`。
- **输入/粘贴没反应**：大概率没点到输入框。先用英文测试：点输入框后输入 `INPUTBOX_OK_123`，能看到就说明焦点正确。
- **弹窗/菜单抢焦点**：如果还在搜索框或弹出左边菜单，按 `Escape` 关闭后再输入。
- **搜索不到**：尝试不同的名字（拼音/备注/微信号）。
