首先，对于任何贡献表示欢迎和感谢。阅读以下内容将进一步帮助本项目变得更好：

（当然，如果您无法理解下列内容，您也不必在贡献时有所顾忌，这毕竟只是建议）

* 当您创建一个关于添加新应用的issue时：
    1. 请确认该应用符合[README](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/README.md)当中的条件
    2. 表明建议添加的分类并附注官网链接
    3. 建议给出简洁的、概括性的描述
    4. 建议给出尽可能多的额外信息，如是否免费、是否开源、是否便携、多语种支持（如果仅支持少数语种则建议表明具体语种）等

* 当您创建一个移除应用的issue时：
    1. 请给出针对于[README](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/README.md)中的条件的矛盾点
        * 如果给出符合[黑名单](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/blacklist.md)的条件，作用是等效的，此时还会考虑拉黑
    2. 其它违反行业基本守则的行为同样会被考虑

>**如果您不了解Markdown语法格式，请勿创建pull request，请新建一个issue**

* 当您创建一个添加新应用的pull request时：
    1. 请确认该应用符合[README](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/README.md)当中的条件
    2. 请标注相关信息：
        * 请用第三级标题写应用名并在应用名处附带官网链接，随后请根据具体信息添加标识logo
            * 如果位于官网主页的下载按钮指向一个二级站点，且安装包URL位于该站点，请使用第六级标题在第二行分开标注官网与下载页面（此时请勿在第一行的应用名处附带官网链接）
            * 标识logo位于`assets`目录下，使用相对路径表示，并且要求带文件后缀名
                * 如果因应用特定界面语言而需要新logo的请[联系owner](https://t.me/EMLVIRUS)
                * 标识logo请按照顺序排列：免费→开源→支持的语种→便携→跨平台
                * 若该应用开源，请使用图片的titile属性注明开源协议、托管站点与开源地址，title格式为：开源协议@托管站点: 开源地址
        * 使用概括性语言描述应用功能：对于一个awesome list而言，**完整简洁的概括**至关重要
    3. 如果该应用创建人具有中国国籍（包含港澳台地区），除非创建人另有要求，请复制到[国产应用目录](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/china-apps.md)中
    4. 如果该应用存在以下情况，请在应用描述后另转一行添加额外描述：
        1. 联网下载或捆绑其它软件安装包，但目标软件具有完善卸载功能且无害、无明显恶意行为的
        2. （仍在维护但）长期未更新且无明显bug的；若不清楚该应用是否仍被维护，请使用删除线表示。
        3. 除C++、.Net framework等之外需要其它额外运行库的，如Java
    5. 在[README](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/README.md)的计数badge处+1，并在[acknowledgement](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/acknowledgement.md)处添加您的信息
        * **如果您不清楚具体实现方式，请到此为止**

* 当您创建一个移除应用的pull request时：
    1. 如果该应用符合[README](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/README.md)当中的争议条件，请添加删除线并移除官网链接
    2. 如果该应用符合[黑名单](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/blacklist.md)的条件，请将其在分类中删除，添加到黑名单，并添加符合的拉黑标准
    3. 在[README](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/README.md)的计数badge处-1，并在[acknowledgement](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/acknowledgement.md)处添加您的信息
        * **如果您不清楚具体实现方式，请到此为止**

如果您有其它疑问，请[联系owner](https://t.me/EMLVIRUS)

---

Any contribution to the repository is always welcome and grateful. If you expect better experience, pls go through contents below:

(Remember these are always **SUGGESTIONS**)

* create an issue for new app request:
    1. pls confirm that the app meets requirement from [README](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/README.md)
    2. give out suggested category & link to official site
    3. a piece of brief & conclusive description is suggested
    4. more info is also suggested: free or not, open source, portable app, internationalization, etc.

* create an issue to remove an existing app:
    1. pls point out which condition in [README](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/README.md) is violated
        * standards in [blacklist](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/blacklist.md) will be equivalently considered. In that case, it can be also blacklisted.
    2. other behaviors as severe violation to industry principle will be also considered

>**If you don't know Markdown, pls create an issue instead of a pull request**

* create a pull request for adding new app:
    1. pls confirm that the app meets requirement from [README](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/README.md)
    2. commit relevant info:
        * pls use h3 to write the app name with link to official site, with marking logos followed
            * if download button on official home points to a secondary page on which there is installer URL, pls use h6 to write official home & download page individually in another line (in this case, do not attach official link in the first lineon the app name).
            * marking logos are under `assets` folder, located with relevant path, with filename suffix.
                * pls [contact owner](https://t.me/EMLVIRUS) if a new logo required for UI language in a specific app
                * arrange the logos in such order: free→open source→supported languages→portable→multi-platform
                * if this app is open source, use the title property of an image to descibe the info as: lisence@host site: open source address
        * descibe the app in conclusive wording: **complete & brief conclusion** is really critical to an awesome list
    3. if the app creator is chinses nationality (including Hong Kong, Macow & Taiwan), pls copy it to [china's app.md](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/china-apps.md) unless the creator asked you not to
    4. pls add extra desciption in another line if the app: 
        1. downloads or bundles other harmless apps
        2. (is still maintained but) do not receive update for a long time and there are no known bugs; strike it through if it is unclear whether it is still being maintained.
        3. requires other libraries than C++, .Net framework, such as Java
    5. count up 1 on the badge in [README](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/README.md) and add your info to [acknowledgement](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/acknowledgement.md)
        * **stop by this step if you don't know how detailedly**

* create a pull request to remove an existing app:
    1. if it is controversial as [README](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/README.md), remove official link and strike it through
    2. if it should be in the [black list](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/blacklist.md), delete it category, add it to black list with the condition number
    3. count down 1 on badge in [README](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/README.md) and add your info to [acknowledgement](https://github.com/EMLVIRUS/Amazing-Windows-Apps/blob/master/acknowledgement.md)
        * **stop by this step if you don't know how detailedly**

If any other questions, pls [contact owner](https://t.me/EMLVIRUS)