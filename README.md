# Living Miniature World · Angels Knoll, Downtown LA — web tour

**研究原型，居民行为及政策效果为模拟假设。**
Research prototype: resident behaviour and policy effects are simulated assumptions.

打开 `index.html` 所在的网址，点“开始参观”即可，不需要安装任何软件。建议用电脑上较新的 Chrome、Edge 或 Firefox；手机可点地面走路、用屏幕按钮旋转和缩放（只做过模拟检查，尚未在真手机上测试）。
Open the page and press "Start tour"; nothing to install. Best in a recent Chrome, Edge or Firefox on a computer with a mouse. On phones, tap the ground to walk and use the on-screen buttons to turn and zoom (checked in emulation only, not yet on a real phone).

版本 / Version 2026-12-06（地图 / map 2026-12-04）。设计方案／模拟演示，并非实测城市行为。Design concept and simulation, not measured city behaviour.

## 内容 / What it is

- 洛杉矶市中心圆形城市模型（直径 1.44 公里），中心是 Angels Knoll 用地。 A walkable round model of Downtown LA, 1.44 km across, centred on the Angels Knoll site.
- 可以扮演 101 在街上走动，五位居民按虚构的日程活动。 Walk as resident 101; five residents follow fictional daily plans.
- 本版加入团队设计的完整楼层与原本颜色、虚构的街边小店和棚下工作区。 This version adds the team design's full floors and true colours, fictional street shops and an open workspace under the canopy.
- 居民、他们的日程和标出的地点都是虚构的；Angels Knoll 建筑是团队的概念设计（R11），并未建成。 Residents, their plans and the marked places are fictional; the Angels Knoll building is the team's concept design (R11), not built.

## 操作 / Controls

| | |
|---|---|
| 左键点地面 / Left-click the ground | 走路 / walk |
| W A S D | 走路 / walk |
| 鼠标滚轮 / Mouse wheel | 缩放 / zoom |
| 右键拖动，或 Q / E / Right-drag, or Q / E | 绕城市旋转 / turn around the city |
| P · F · R | 全景 · 回到 101 · 重置视角 / panorama · back to 101 · reset view |
| G · H | 阴影开关 · 帮助卡片 / shadows · help card |

## 网页版没有的内容 / Not in the web tour

- 车流和车库、100 位居民、对话和政策界面。 Traffic and the garage, the 100 residents, conversations and policy screens.
- 电梯和多层公共通道、进入建筑室内。 Lifts and the multi-level public ways, walking into the building.
- 居民逛店和就座、中央花园到访流程、坐下聊天。 Residents visiting shops or sitting down, the garden visit, seated chats.

## 版本记录 / Versions

- **2026-12-06**：地图为 2026-12-04 版（团队设计的完整楼层与原本颜色），场景代码取 2026-12-06 的稳定版本；新增手机屏幕按钮。 Map of 2026-12-04 (full floors and true colours), scene code from the stable version of 2026-12-06; on-screen buttons for phones.
- **2026-12-03**：首次发布（提交 `c69a6b6`）。 First release (commit `c69a6b6`).

## 数据来源 / Data credits

- Map data © OpenStreetMap contributors, available under the Open Database License (ODbL): https://www.openstreetmap.org/copyright
- Building outlines: Los Angeles County.
- Building heights: USGS 3D Elevation Program (3DEP) lidar, 2023.
- Angels Knoll R11: team concept design, not built.

## 软件 / Software

Made with Godot Engine (https://godotengine.org), MIT license. Engine and third-party license texts: `LICENSES.txt`.
This folder holds only the exported tour; the project source, research data and working files are not part of it.
