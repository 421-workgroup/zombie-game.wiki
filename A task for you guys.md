# 一个现在可以做的事情

这个任务可以帮助大家熟悉git的使用。以下为步骤：

- 在`zombie-game`文件夹内，打开命令提示符执行命令：

  ```cmd
  git pull
  ```

  这样就会把我之前上传到GitHub的更改下载、并合并到你的本地仓库。

  > 本来`git pull`包含了两步：`git fetch`和`git merge`。 `fetch`只是把远程的仓库下载到本地，而`merge`才将下载下来的更改合并到本地仓库。

- 在zombie\Resources\characters目录下，我们用来存放各个人物的图片。目前我已经做好了一个brownfellow_right.PNG文件，它表示黄色的枪手朝向右方时的图片，是从原僵尸危机游戏中截屏下来的。

  除了截屏，我们还要通过Photoshop将背景去掉，即用透明通道来填充背景色。用Photoshop的魔术棒工具可以很快完成这一步。

- 现在characters目录下存有未处理的两个`brownfellow_raw`，和一个`whitezombie_raw`，请将它们用photoshop截成只包含一个枪手或者僵尸的图片，并将背景色填充为透明通道。