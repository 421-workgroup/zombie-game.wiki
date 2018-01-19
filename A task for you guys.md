# 一个现在可以做的事情

这个任务可以帮助大家熟悉git的使用。以下为步骤：

- 在`zombie-game`文件夹内，打开命令提示符(除了命令提示符，VS Code也有集成的Git工具，我觉得挺好用。)执行命令：

  ```cmd
  git pull
  ```

  这样就会把我之前上传到GitHub的更改下载、并合并到你的本地仓库。

  > 本来`git pull`包含了两步：`git fetch`和`git merge`。 `fetch`只是把远程的仓库下载到本地，而`merge`才将下载下来的更改合并到本地仓库。

- 在zombie\Resources\characters目录下，我们用来存放各个人物的图片。目前我已经做好了一个brownfellow_right.PNG文件，它表示黄色的枪手朝向右方时的图片，是从原僵尸危机游戏中截屏下来的。

  除了截屏，我们还要通过Photoshop将背景去掉，即用透明通道来填充背景色。用Photoshop的魔术棒工具可以很快完成这一步。

- 现在characters目录下存有未处理的两个`brownfellow_raw`，和一个`whitezombie_raw`，请将它们用photoshop截成只包含一个枪手或者僵尸的图片，并将背景色填充为透明通道。

- 修改完后，按`[人物类型]_[朝向].PNG`命名，添加到同一个目录。

下面是将你的更改推送到GitHub的步骤：

- 在命令提示符下输入这条命令，或者可以通过点VS Code里集成的Git工具的加号按钮。

  ```cmd
  git add Resources\characters\*.PNG
  ```

  这一步将你所做的更改(即添加的几个PNG文件)暂存，在最后“提交”前，每一次暂存的内容将会累积。

- 提交，或者可以通过点VS Code里集成的Git工具的“对勾”按钮(这一步仅仅是提交到了本地)：

  ```cmd
  git commit -m "在这里写你在这次提交中做了什么事情"
  ```

- 推送到Github，可能需要你输用户名和密码：

  ```cmd
  git push
  ```

  ​