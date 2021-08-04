[paperupdater-class]: https://theasgard.github.io/PaperUpdater/fun/asgard/PaperUpdater.html
[paperupdater-utils-class]: https://theasgard.github.io/PaperUpdater/fun/asgard/PaperUpdater.Utils.html

[build-class]: https://theasgard.github.io/PaperUpdater/fun/asgard/Build.html
[change-class]: https://theasgard.github.io/PaperUpdater/fun/asgard/Change.html

[downloadaction-class]: https://theasgard.github.io/PaperUpdater/fun/asgard/DownloadAction.html
[deleteaction-class]: https://theasgard.github.io/PaperUpdater/fun/asgard/DeleteAction.html
[erroraction-class]: https://theasgard.github.io/PaperUpdater/fun/asgard/ErrorAction.html

## This update has brought a lot of changes, so please read the entire text below carefully ❤

In this update we decided to add more features and therefore we are gradually transforming **PaperUpdater** into **JavaPaperAPI** :)

## 🟢 - The following classes have been added:
> * ### [Build][build-class]
> * ### [Change][change-class]

## 📛 - The following methods have been removed:
> ### [**PaperUpdater:**][paperupdater-class]
> * List\<File\> **getSortedPapers()**
> * List\<File\> **getPapers()**
> * String **getMinecraftVersion()**

> ### [**ErrorAction**][erroraction-class]
> * boolean **isError()**

## ⚠ - The following methods have been updated:
> ### [**PaperUpdater:**][paperupdater-class]
> * String **getCurrentPaperBuild()** --\> [Build][build-class] **getCurrentPaperBuild()**
> * String **getLatestBuild()** --\> [Build][build-class] **getLatestBuild()**

> ### [**PaperUpdater.Utils:**][paperupdater-utils-class] <br/>
> * String **getBuildFromJar(String)** --\> int **getBuildIdFromJar​(String)**
> * String **getJarFromBuild(String)** --\> String **getJarFromBuildId​(int)**

> ### [**DownloadAction**][downloadaction-class] <br/>
> * File **getFile()** --\> [Build][build-class] **getBuild()**

## 💚 - The following methods have been added:
> ### [**PaperUpdater:**][paperupdater-class]
> * [PaperUpdater][paperupdater-class] **setJavaPath​(String)**
> * String **getJavaPath()** 

> ### [**PaperUpdater.Utils:**][paperupdater-utils-class] <br/>
> * List\<[Build][build-class]\> **getBuilds()**
> * List\<File\> **getFilteredPapers()**
> * List\<File\> **getPapers()**
> * [Build][build-class] **getBuildById​(int)**