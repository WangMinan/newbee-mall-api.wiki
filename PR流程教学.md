<div align="center">
    <h1>
        GitHub的PR流程
    </h1>
</div>

## 1.知识准备

我们在GitHub上看到一个优秀的开源项目，希望化为己用时，可以将该项目fork到自己的仓库。同时通过PR流程将自己作出的变更反馈给项目的原始作者，由原始作者决定是否将你的提交合并到分支中。那么什么是PR流程呢？

**PR流程全称为Pull Request流程。**在项目流程中一般会碰到两种情况的PR。

## 2. PR流程的两种情况

### 2.1 Fork他人仓库后合并提交

![image-20221207145749365](https://cdn.jsdelivr.net/gh/WangMinan/Pics/image-20221207145749365.png)

在他人仓库的界面可以选择Fork按钮将仓库Fork到自己的仓库。此后如果希望将自己的修改也提交给初始创作者，可以在个人仓库的`PullRequest`位置选择绿色的`CreatePullRequest`按钮。这将引导你完成提交PR请求的操作。

<img src="https://cdn.jsdelivr.net/gh/WangMinan/Pics/image-20221207150010450.png" alt="image-20221207150010450" style="zoom:50%;" />

Git将会引导你修正版本冲突，完毕后，你可以选择你希望合并的仓库与对应的分支，并完成提交请求。

注意，merge时要选择咱们之前拷贝的项目，不要合并到原来的项目中去

<img src="https://cdn.jsdelivr.net/gh/WangMinan/Pics/image-20221207150053794.png" alt="image-20221207150053794" style="zoom:50%;" />

### 2.2 不同分支的提交

这是我们本次项目中将要使用到的技术。由于我们本次实验的仓库是Fork来的，因此不允许各位成员再Fork到自己的仓库中。在无法建立这种关系的情况下，如果希望使用PR流程，则可以新建分支后提交合并分支的PR请求。通过不同的分支控制版本差异。接下来将介绍有关操作。

两种情况的最终操作都是分支的合并，接下来介绍具体操作方法。

## 3. 具体操作

### 3.1 建立新分支

该操作在GitHub Desktop或IDEA中均可以可视化方式进行，接下来以GitHub Desktop为例进行演示。

+ 在下图所示位置点击new Branch。该操作将会引导你完成新分支的创建。

<img src="https://cdn.jsdelivr.net/gh/WangMinan/Pics/image-20221207150609942.png" alt="image-20221207150609942" style="zoom: 67%;" />

+ 为自己的分支起一个名字，并选择是否要将现有改动移动到新分支(一般选择'是')。

  ![image-20221207150710586](https://cdn.jsdelivr.net/gh/WangMinan/Pics/image-20221207150710586.png)

### 3.2 将本地分支推送到远端。

   这样我们就能在刚才的分支界面看见新建的分支了。

### 3.3 按照步骤提交PR请求。

  <img src="https://cdn.jsdelivr.net/gh/WangMinan/Pics/image-20221207154939560.png" alt="image-20221207154939560" style="zoom: 67%;" />

  <img src="https://cdn.jsdelivr.net/gh/WangMinan/Pics/image-20221207154957847.png" alt="image-20221207154957847" style="zoom:80%;" />

+ 记得在右侧的review中将我或者其他同学设置为审核人

  <img src="https://cdn.jsdelivr.net/gh/WangMinan/Pics/image-20221207155030102.png" alt="image-20221207155030102" style="zoom:67%;" />

+ 添加成功

  ![image-20221207155054480](https://cdn.jsdelivr.net/gh/WangMinan/Pics/image-20221207155054480.png)

+ 最后成功完成PR

  ![image-20221207155117931](https://cdn.jsdelivr.net/gh/WangMinan/Pics/image-20221207155117931.png)

+ 等待我或者其他同学审核即可

  ![image-20221207155132286](https://cdn.jsdelivr.net/gh/WangMinan/Pics/image-20221207155132286.png)

+ 完成后结果如下

  ![image-20221207160125933](https://cdn.jsdelivr.net/gh/WangMinan/Pics/image-20221207160125933.png)