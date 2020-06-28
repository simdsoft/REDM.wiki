## Q: 在OnInitDialog更新了界面，如何立刻生效?
A: 使用SendMessage(WM_PAINT)，请求更新界面即可。