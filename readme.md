张氏族谱 · 网页版（云端同步版）

族谱数据存放在 GitHub 仓库的一个 JSON 文件里，网页每次打开都从仓库读取最新内容；维护人登录后所改的内容会自动提交回仓库。这样所有人打开网址看到的都是同一份最新族谱。

一、目录结构

zupu-web/
├── index.html        网页本体（放到仓库根目录）
├── data/
│   └── zupu.json     族谱数据（网页自动读写，首次保存时自动创建）
└── README.md         本说明


二、部署到现有站点

站点地址：https://accesszx.github.io/zupu/ ，对应仓库 accesszx/zupu（默认分支 main）。





把 index.html 上传到仓库根目录（覆盖原有同名文件）。



把 data/zupu.json 上传到仓库的 data/ 目录。



打开仓库 Settings → Pages，Source 选 Deploy from a branch，分支选 main，目录选 /(root)，保存。



等 1～2 分钟，打开 https://accesszx.github.io/zupu/ 即可看到新版页面。



网页默认读取的地址就是 accesszx / zupu / 分支 main / 文件 data/zupu.json。若仓库名、分支或文件路径不同，可在页面「维护人登录」弹层里改，之后在「权限设置 → 云同步设置」里也能随时修改。

三、创建维护用的访问令牌

只有持有仓库写权限的人才能修改族谱，凭据是一枚 GitHub 访问令牌（不会出现在网页里，只存在你自己的浏览器）。





登录 GitHub，进入 Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token。



Repository access 选 Only select repositories，勾选 accesszx/zupu。



Permissions 里展开 Repository permissions，把 Contents 设为 Read and write（其余留默认/无）。



生成后复制令牌（形如 github_pat_…），妥善保存——离开页面后 GitHub 只显示这一次。

四、日常维护





打开网页，点右上角 维护人登录，填入仓库账号、仓库名、分支、数据文件路径与访问令牌，点「进入编辑模式」。



进入后可新增/删除成员、改姓名性别生卒与生平、上传或删除照片、调整同一世的先后顺序。所有改动会在约 1 秒后自动提交到仓库，顶栏状态显示「同步中… / 已同步云端」。



家人无需任何口令，直接打开网址即可浏览；若页面一直开着，点顶栏 拉取最新 可同步维护人的新改动，重新打开页面则自动读取最新。

五、迁移原有数据





在原版网页的编辑模式里点「导出备份」，得到一个 …-备份-YYYYMMDD.json 文件。



在新版网页登录维护人后，进入「权限设置 → 从备份文件恢复数据」，选择该文件，数据会立即同步到仓库。

六、常见问题





保存提示「云端已被其他人更新」：说明仓库里的数据在你编辑期间被改过。点「拉取最新」载入最新内容，再重新修改保存即可。



保存提示「令牌无权写入」：令牌缺少该仓库的 Contents 写权限，或仓库名填错。



浏览需要口令吗：不需要。数据文件在仓库里，凡知道网址者都能查看；如需限制访问，请改用私有仓库并配合令牌。



照片会一起上传吗：会。照片在浏览器端自动压缩后随数据一并提交到仓库，所以成员照片越多，数据文件越大；建议每张照片保持适度而非原图。



页面样式或图表没显示：网页头部引用了两个外部脚本（Tailwind、ECharts）。若网络访问不到该地址，可把它们换成公共 CDN 地址，其余功能不受影响。