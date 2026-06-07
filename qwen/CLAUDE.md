# ccrl60946701 - Coding Task

修复 `UserProfile.tsx` 中用户资料编辑页面的bug：点击“保存”按钮后，调用了 `updateProfile` API，但API返回的响应格式是 `{success, data}`，目前组件只检查了 `success` 字段，未处理 `data`。同时，保存成功后页面没有自动刷新显示新数据，且缺少加载状态指示。另外，若API返回错误，应显示具体错误信息而非静默失败。

## Requirements
- Language: TypeScript
- Type: 外部前端bug修复
- Please implement a complete solution in the appropriate files
- Create files in the src/ directory
- Make sure the code is runnable