# RLC 震荡时域波形

无需后端、可直接部署到 GitHub Pages 的交互演示。

## 页面

- `index.html`：所有交互实验的总入口
- `series-rlc.html`：串联 RLC 零输入响应，可调 `R / L / C / V₀`
- `series-rlc-frequency-response.html`：串联 RLC 频率响应，可调 `R / L / C`，支持宽频缩放、悬停读数、谐振峰和相位观察
- `crystal-bvd-frequency-response.html`：串联 `Rm–Lm–Cm` 支路与并联 `Cp` 的 BVD 频率响应，可调四个参数并观察 `fs / fp`、阻抗峰谷、导纳和相位
- `series-rlc-polarity.html`：串联 RLC 过阻尼放电的电流方向与元件实际极性图解
- `parallel-rlc.html`：并联 RLC 欠阻尼、临界阻尼、过阻尼对比，可调 `L / C / I₀`

并联页面同时展示：

- 三种阻尼的同轴时域波形
- 欠阻尼指数包络
- 三种状态在复平面的极点位置
- 电感、电容与总储能随时间的变化

本地预览：直接双击 `index.html`，或在当前目录启动任意静态文件服务器。

GitHub Pages 设置：

1. 打开仓库的 `Settings → Pages`
2. `Source` 选择 `Deploy from a branch`
3. 选择 `main` 分支和 `/ (root)`
4. 保存并等待部署完成
