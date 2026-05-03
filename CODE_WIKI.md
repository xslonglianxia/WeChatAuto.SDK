# WeChatAuto.SDK 项目Code Wiki

## 一、项目概述

### 1.1 项目简介

WeChatAuto.SDK 是一款面向人工智能场景的微信PC客户端自动化框架，基于。NET平台与UI Automation技术开发。该框架提供了丰富的微信操作API，支持消息收发、群聊管理、好友管理、朋友圈操作等多种功能，并专为集成大语言模型（LLM）上下文交互场景设计。SDK支持依赖注入机制，可轻松将自定义服务集成到自动化流程中。

### 1.2 核心特性

该框架具备以下核心能力：消息操作方面支持文字、表情、文件发送以及@提醒和消息转发功能；群聊管理方面支持创建群聊、添加或移除成员、更新群公告等操作；朋友圈操作方面支持动态获取、点赞和评论功能；通讯录管理方面支持自动添加好友、管理联系人、处理新好友请求等操作。此外，框架还提供消息监听功能，可为LLM提供上下文信息。框架同时支持纯软件自动化和硬件键鼠模拟器两种操作模式，以满足不同业务场景和安全等级需求。

### 1.3 技术栈

本项目采用。NET Framework 4.8及。NET 6.0+多目标框架设计，支持net48、net481、net6.0-windows、net7.0-windows、net8.0-windows、net9.0-windows和net10.0-windows等多个版本。项目核心依赖包括：FlaUI.Core（5.0.0版本）作为UI自动化引擎，Microsoft.Extensions.DependencyInjection（9.0.10版本）提供依赖注入支持，Newtonsoft.Json（13.0.3版本）处理JSON序列化，以及OneOf（3.0.271版本）实现多类型返回值支持。

---

## 二、项目架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────────────┐
│                         WeChatAuto.SDK                              │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────────┐ │
│  │   Examples  │  │WeChatAuto   │  │WeAutoCommon │  │  WeChat    │ │
│  │  (示例项目)  │  │   .MCP     │  │ (公共库)    │  │Auto.Tests  │ │
│  └─────────────┘  └─────────────┘  └─────────────┘  └────────────┘ │
├─────────────────────────────────────────────────────────────────────┤
│                          WeChatAuto                                 │
│  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────┐ │
│  │Components │ │  Models   │ │ Services  │ │  Utils    │ │Extent │ │
│  │  (组件层)  │ │  (模型层)  │ │  (服务层)  │ │  (工具层)  │ │ions   │ │
│  └───────────┘ └───────────┘ └───────────┘ └───────────┘ └───────┘ │
├─────────────────────────────────────────────────────────────────────┤
│                          WeAutoCommon                               │
│  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────┐ │
│  │  Enums    │ │  Models   │ │   Utils   │ │  Configs  │ │Simula │ │
│  │  (枚举)    │ │  (模型)    │ │  (工具)    │ │  (配置)    │ │tor    │ │
│  └───────────┘ └───────────┘ └───────────┘ └───────────┘ └───────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 模块职责划分

**WeAutoCommon公共库**作为基础设施层，提供了枚举定义、数据模型、配置类、工具函数和模拟器支持等核心组件。该库不依赖WeChatAuto主项目，可独立被其他项目引用。

**WeChatAuto核心库**包含Components组件层、Models模型层、Services服务层、Utils工具层和Extentions扩展方法层。Components层封装了微信客户端的各个UI组件，如WeChatClient、WeChatMainWindow、Navigation等；Models层定义了消息上下文、聊天消息等数据模型；Services层提供了WeAutomation初始化服务和KMSimulatorService模拟器服务；Utils层实现了截图、录屏、剪贴板等辅助功能；Extentions层提供了FlaUI元素的扩展方法。

**WeChatAuto.MCP模块**是基于Model Context Protocol的服务器实现，允许通过MCP协议与微信自动化框架进行交互，便于对接各类AI智能体平台。

### 2.3 解决方案结构

```
WeChatAuto.SDK.sln
├── WeChatAuto                    # 核心SDK库项目
│   ├── Components/              # UI组件封装
│   ├── Models/                  # 数据模型
│   ├── Services/                # 服务层
│   ├── Utils/                   # 工具类
│   └── Extentions/              # 扩展方法
├── WeAutoCommon                 # 公共基础库
│   ├── Enums/                   # 枚举定义
│   ├── Models/                  # 数据模型
│   ├── Utils/                   # 工具函数
│   ├── Configs/                 # 配置类
│   ├── Interface/               # 接口定义
│   ├── Exceptions/              # 异常定义
│   └── Simulator/               # 模拟器支持
├── WeChatAuto.MCP              # MCP服务器
├── WeChatAuto.Tests            # 单元测试
└── Examples/                   # 示例项目
    ├── demo01/                 # 基础消息发送示例
    ├── demo02/                 # 消息监听示例
    └── demo03/                 # 高级功能示例
```

---

## 三、核心模块详解

### 3.1 WeChatClient组件

WeChatClient是微信客户端的核心封装类，代表一个微信客户端实例。每个微信客户端包含一个通知图标（WeChatNotifyIcon）和一个主窗口（WeChatMainWindow），通过昵称（NickName）进行区分。该类实现了IDisposable接口，支持资源释放管理。

**主要属性**：WxNotifyIcon用于获取通知图标对象，WxMainWindow用于获取主窗口对象，NickName返回微信昵称，AppRunning表示客户端是否正在运行。

**核心方法**包括：发送消息系列方法（SendWho用于单发，SendWhos用于群发），支持文字、表情、文件等多种消息类型；搜索功能方法（SearchSomething、SearchChat、SearchContact）用于在不同页面执行搜索操作；会话操作方法（GetVisibleConversations、GetAllConversations、ClickConversation等）用于管理会话列表；群聊管理方法（GetChatGroupMemberList、CreateOrUpdateOwnerChatGroup、AddOwnerChatGroupMember等）提供完整的群管理能力；通讯录操作方法（GetAllFriends、AddFriend、RemoveFriend等）支持好友管理；监听器方法（AddMessageListener、AddFriendRequestAutoAcceptListener、AddMomentsListener等）实现各类事件监听功能。

### 3.2 WeChatClientFactory工厂类

WeChatClientFactory是微信客户端工厂类，负责管理多个微信客户端实例。该类采用单例模式管理客户端实例，支持多微信同时连接场景。

**核心职责**：初始化所有已打开的微信客户端实例；通过昵称获取对应的WeChatClient对象；维护微信客户端字典（_wxClientList）；处理微信通知图标的任务栏定位；支持视频录制功能的启动和停止。

**初始化流程**：首先调用FetchAllWxClients方法扫描任务栏中的微信通知图标，然后通过UI Automation获取每个微信窗口的主窗口对象，接着创建对应的WeChatClient和WeChatMainWindow实例，最后将实例注册到字典中以昵称为键进行管理。

### 3.3 WeChatMainWindow主窗口类

WeChatMainWindow是微信主窗口的封装类，包含了聊天内容区、导航栏、搜索框、会话列表等核心子组件。该类通过IWeChatWindow接口定义了窗口操作的标准契约。

**子组件构成**：Navigation组件负责导航栏操作，支持在聊天、通讯录、收藏、朋友圈等功能页面间切换；Search组件封装了搜索功能，可在聊天列表、通讯录、收藏等页面执行搜索；Conversations组件管理会话列表，提供获取会话、定位会话、点击会话等操作；Moments组件处理朋友圈相关功能，包括获取动态、点赞、评论和监听；AddressBook组件负责通讯录管理，提供好友列表获取、添加、删除等操作。

### 3.4 Sender发送组件

Sender是聊天内容区的发送者组件，负责消息的输入和发送操作。该组件封装了文本框操作、工具栏按钮交互、文件发送等底层实现。

**核心功能**：SendMessage方法用于发送文本消息，支持@好友功能；SendFile方法通过剪贴板粘贴文件路径实现文件发送；SendEmoji方法支持通过索引或名称发送表情；SendVoiceChat和SendVideoChat方法分别用于发起语音和视频聊天；GetContentArea方法返回消息输入框元素；GetSendButton方法获取发送按钮元素。

### 3.5 Navigation导航组件

Navigation组件封装了微信客户端左侧导航栏的操作，支持切换不同的功能页面。

**支持的导航类型**定义在NavigationType枚举中，包括：聊天（默认页面）、通讯录、收藏、聊天文件、朋友圈、搜一搜、视频号、看一看、小程序面板、手机、设置及其他共11种导航类型。

**核心方法**：SwitchNavigation方法通过NavigationType参数切换到指定页面，内部通过WxLocationCaches缓存机制提高元素定位效率；GetWxId方法获取当前微信账号的wxid；SaveOwnerAvator方法保存当前用户头像到指定路径。

### 3.6 Moments朋友圈组件

Moments组件封装了朋友圈相关的所有操作，包括动态获取、点赞、评论和监听功能。该组件支持普通模式和静默模式两种工作方式。

**核心方法**：GetMomentsList方法获取朋友圈动态列表，支持滚动加载更多内容；GetMomentsListSilence方法以静默模式获取朋友圈列表，不会激活朋友圈窗口；LikeMoments方法对指定好友的朋友圈进行点赞；ReplyMoments方法对朋友圈进行评论；AddMomentsListener方法添加朋友圈监听，支持自动点赞和自定义回调处理。

### 3.7 AddressBookList通讯录组件

AddressBookList组件封装了通讯录相关操作，包括好友管理、公众号管理、新好友请求处理等。

**核心方法**：GetAllFriends方法获取通讯录中的所有好友列表；LocateFriend方法定位并滚动到指定好友位置；GetAllOfficialAccount方法获取所有公众号列表；GetAllWillAddFriends方法获取待添加的好友请求列表；PassedAllNewFriend方法自动通过所有（或符合关键词条件的）新好友请求，并支持自动添加备注和标签；AddFriends方法通过微信号或手机号添加好友；RemoveFriend方法删除指定好友。

### 3.8 ChatContent聊天内容组件

ChatContent组件封装了聊天内容区域的UI元素和操作，包括消息列表、消息气泡、聊天头等子元素。

**核心属性**：ChatHeader返回聊天头信息，包含好友昵称、群人数等；ChatBody返回聊天内容区域；ChatType返回聊天类型（好友、群聊、公众号、其他）；FullTitle返回完整的聊天标题。

### 3.9 WeAutomation服务

WeAutomation是框架的初始化服务类，提供了两种初始化模式：外部依赖注入模式和内部依赖注入模式。

**外部依赖注入模式**适用于已有依赖注入框架的应用，通过Initialize方法接收IServiceCollection参数，将SDK服务注册到外部容器中。

**内部依赖注入模式**适用于没有依赖注入框架的简单应用，通过无参Initialize方法创建内部ServiceCollection并自动构建ServiceProvider。

**配置选项**：通过WeChatConfig类配置各项参数，包括ListenInterval（消息监听间隔）、MomentsListenInterval（朋友圈监听间隔）、DebugMode（调试模式）、EnableRecordVideo（视频录制）、EnableMouseKeyboardSimulator（键鼠模拟器）等。

---

## 四、数据模型

### 4.1 FriendInfo好友信息模型

FriendInfo类封装了微信好友的详细信息，包含以下属性：NickName表示好友昵称；MemoName表示备注名；Area表示地区信息；Lable表示标签列表；SameGroupNumber表示共同群数量；Signature表示个性签名；Source表示好友来源；WxId表示微信ID；AvatarPath表示头像保存路径；AvatarImage表示头像图片对象；FriendSearchResult表示查询结果枚举。

### 4.2 Conversation会话模型

Conversation类封装了会话信息，包含会话名称、会话类型、会话状态、会话时间、未读消息数、会话头像等属性。通过GetVisibleConversations方法可获取当前可见的会话列表。

### 4.3 ChatContext消息上下文模型

ChatContext类是消息监听回调中的核心上下文对象，包含以下关键属性：TitleInfo（标题信息）、ServiceProvider（依赖注入服务提供者）、MainWindow（微信主窗口对象）。开发者可通过ServiceProvider获取注入的自定义服务（如LLM服务），实现业务逻辑扩展。

### 4.4 MomentItem朋友圈动态模型

MomentItem类封装了朋友圈动态信息，包含以下属性：Who表示发布者昵称；Content表示动态内容；Time表示发布时间；ListItemName表示列表项名称；ListItemKey表示列表项唯一标识；ReplyItems表示评论列表；Likers表示点赞列表。类中还定义了IsMyLiked（我是否已点赞）、IsMyEndReply（我是否是最后回复者）、IsIncludeMyReply（是否包含我的回复）等便捷属性。

### 4.5 MessageContext消息上下文模型

MessageContext类封装了消息监听到的上下文信息，包含NewMessages（新消息列表）、AllMessages（所有消息列表）等属性，以及IsBeAt（是否被@）、IsBeReferenced（是否被引用）、IsBeTap（是否被拍一拍）等判断方法。

### 4.6 ChatSimpleMessage简单消息模型

ChatSimpleMessage类封装了聊天消息的简化信息，用于快速获取消息列表。包含消息发送者、消息内容、消息时间等基础属性。

---

## 五、依赖关系

### 5.1 项目依赖关系图

```
WeChatAuto.MCP
      │
      ▼
WeChatAuto
      │
      ├──► Components ──► Models
      │        │
      │        ├──► Services ──► Utils
      │        │
      │        └──► Extentions
      │
      └──► WeAutoCommon
               │
               ├──► Enums
               ├──► Models
               ├──► Utils
               ├──► Configs
               ├──► Interface
               ├──► Exceptions
               └──► Simulator
```

### 5.2 NuGet包依赖

**WeAutoCommon项目依赖**：FlaUI.Core（5.0.0）和FlaUI.UIA2、FlaUI.UIA3（5.0.0）提供UI自动化能力；Newtonsoft.Json（13.0.3）用于JSON序列化；OneOf（3.0.271）支持多类型返回值；System.Threading.Channels（9.0.10）用于异步通信。

**WeChatAuto项目依赖**：上述所有依赖加上Microsoft.Extensions.DependencyInjection、Microsoft.Extensions.Logging系列包（9.0.10版本）提供依赖注入和日志记录功能。

### 5.3 第三方库说明

**FlaUI**：一个成熟的。NET UI自动化框架，封装了UIA2和UIA3两种UI Automation API，提供了更友好的面向对象接口。项目主要使用UIA3进行UI元素定位和操作。

**OneOf**：一个优雅的多类型返回值库，类似于F#的Result类型，支持在多个类型中选择一个作为返回值。在SDK中广泛用于支持单参数和数组参数的可选接受。

---

## 六、枚举定义

### 6.1 NavigationType导航类型枚举

定义在WeAutoCommon.Enums命名空间中，包含以下枚举值：聊天（默认）、通讯录、收藏、聊天文件、朋友圈、搜一搜、视频号、看一看、小程序面板、手机、设置及其他。

### 6.2 ChatType聊天类型枚举

用于区分聊天类型，包括：好友（单聊）、群聊（群组聊天）、公众号（订阅号）、服务通知、腾讯新闻、微信团队、文件传输助手、其他等类型。

### 6.3 ChatBoxToolBarType工具栏按钮类型枚举

定义聊天输入框工具栏的按钮类型，包括：表情、发送文件、截图、聊天记录、直播、语音聊天、视频聊天等按钮。

### 6.4 MessageType消息类型枚举

定义消息的类型分类，包括文本消息、图片消息、语音消息、视频消息、文件消息、卡片消息等多种类型。

### 6.5 ActionType操作类型枚举

定义自动化操作的类型，用于日志记录和操作追踪。

---

## 七、配置类

### 7.1 WeChatConfig配置类

WeChatConfig是微信自动化框架的主配置类，通过WeAutomation.Initialize方法的options参数进行配置。

**核心配置项**：DefaultSavePath指定下载文件和图片的默认保存路径，默认为当前目录下的wxauto_download文件夹；ListenInterval设置消息监听的时间间隔（秒），默认5秒；MomentsListenInterval设置朋友圈监听的时间间隔（秒），默认10秒；NewUserListenerInterval设置新好友监听的时间间隔（秒），默认5秒；DebugMode设置是否启用调试模式，启用后会在元素高亮显示；CaptureUIPath设置UI截图保存路径，默认为当前目录下的Captures文件夹；EnableRecordVideo设置是否启用视频录制功能；EnableMouseKeyboardSimulator设置是否启用键鼠模拟器；KMDeviceVID和KMDevicePID设置键鼠模拟器的设备标识；KMVerifyUserData设置键鼠模拟器的校验数据；ProcessDpiAwareness设置进程DPI感知级别。

### 7.2 Language静态类

Language类用于设置和获取当前语言环境，支持简体中文（Cn）、繁体中文（CnT）和英文（En）三种语言。

---

## 八、工具类

### 8.1 UIThreadInvoker

UIThreadInvoker是UI线程调用封装类，确保UI自动化操作在正确的线程上执行。该类创建专用线程处理UI Automation调用，避免跨线程访问UI元素的问题。

### 8.2 RandomWait

RandomWait工具类提供随机等待功能，用于模拟人类操作的随机性，降低被检测为自动化行为的风险。常用方法包括Wait（通用随机等待）、WaitTextBoxReady（等待文本框就绪）等。

### 8.3 WinApi

WinApi类封装了Windows API调用，包括获取顶层窗口句柄、获取进程ID等底层操作。

### 8.4 DpiAwareness

DpiAwareness工具类用于设置进程的DPI感知级别，确保在不同DPI设置下UI元素定位的准确性。

### 8.5 ClipboardApi

ClipboardApi工具类封装了剪贴板操作，用于文件发送等需要粘贴功能的场景。

### 8.6 ClickHighlighter

ClickHighlighter工具类用于在调试模式下高亮显示被点击的UI元素，便于开发者观察自动化操作的目标位置。

### 8.7 EmojiListHelper

EmojiListHelper工具类提供了微信表情包的索引和名称映射，支持通过索引或描述发送特定表情。

---

## 九、扩展方法

### 9.1 AutomationElementExtensions

为FlaUI的AutomationElement类提供了丰富的扩展方法，包括：DrawHighlightExt（元素高亮）、SilenceClickExt（静默点击）、IsClickable（检查是否可点击）等。

### 9.2 ClickEnhanceExtentions

增强了FlaUI的点击操作，提供了更可靠的元素点击实现，包括坐标偏移、点击前等待元素可点击状态等。

### 9.3 KMSimulatorExtensions

为键鼠模拟器提供了FlaUI元素的扩展方法封装。

### 9.4 SilenceActionTools

提供静默操作工具类，在不激活窗口的情况下执行UI操作，降低自动化行为的可见性。

### 9.5 TypeNewStringExtentions

提供文本输入扩展方法，支持向文本框输入字符串。

### 9.6 WindowSlienceAction

提供窗口静默操作扩展方法。

---

## 十、项目运行方式

### 10.1 环境要求

**操作系统**：Windows 10/11或Windows Server系列

**。NET环境**：。NET Framework 4.8及以上，或。NET 6.0/7.0/8.0/9.0/10.0（Windows版本）

**微信客户端**：微信PC客户端 3.9.12.55版本（基于该版本UI结构开发）

**开发工具**：Visual Studio 2022或更高版本，或VS Code配合C#扩展

### 10.2 项目构建

克隆项目仓库后，使用Visual Studio打开WeChatAuto.SDK.sln解决方案文件，还原NuGet包依赖，然后选择目标框架进行编译。也可以通过命令行执行dotnet build命令进行构建。

### 10.3 示例代码运行

项目提供了三个示例项目演示不同功能：

**demo01**演示基础消息发送功能，创建控制台项目后引用WeChatAuto.SDK包，配置目标框架为netxx-windows格式，然后按照快速开始章节的代码示例编写主程序。

**demo02**演示消息监听功能，展示了如何注册消息监听器、处理收到的消息、以及通过依赖注入获取自定义服务。

**demo03**演示更多高级功能，包括朋友圈操作、群管理等。

### 10.4 MCP服务器运行

如需通过MCP协议与框架交互，需要运行WeChatAuto.MCP项目。配置。vscode/mcp.json文件指定MCP服务器的启动命令，然后通过支持MCP的AI客户端（如VS Code的Copilot Chat）进行交互。

### 10.5 配置说明

首次使用需要配置WeChatConfig的各个选项。DebugMode用于开发调试，生产环境建议关闭；EnableMouseKeyboardSimulator需要配合硬件键鼠模拟器使用，高敏感操作场景建议启用以降低风控风险；ListenInterval等监听间隔参数可根据业务需求调整，过短的间隔可能增加风控风险。

### 10.6 注意事项

**风控风险**：频繁操作可能触发微信风控机制，建议控制操作频率、使用键鼠模拟器、避免短时间内大量操作。高敏感场景（如群内添加好友）强烈建议使用键鼠模拟器。

**版本兼容性**：SDK基于微信PC客户端3.9.12.55版本的UI结构开发，不同微信版本可能存在UI元素定位差异。如发现兼容性问题，请联系开发者获取支持。

**资源释放**：使用WeChatClientFactory后，建议在应用结束时调用Dispose方法释放资源，或将代码放在using块中自动管理。

**多实例支持**：框架支持同时管理多个微信客户端，通过WeChatClientFactory.GetWeChatClient方法传入微信昵称获取对应实例。

---

## 十一、接口定义

### 11.1 IWeChatWindow接口

IWeChatWindow是微信窗口的统一接口抽象，定义了窗口操作的标准契约。WeChatMainWindow类实现了该接口，提供了主窗口的通用操作能力，包括：SelfWindow属性返回底层Window对象；ProcessId属性返回进程ID；SilenceEnterText方法静默输入文本；SilenceClickExt方法静默点击元素；SilencePasteSimple方法静默粘贴文本。

---

## 十二、异常定义

### 12.1 WindowNotExistException

WindowNotExistException是窗口不存在异常，当UI Automation无法找到指定的窗口元素时抛出。该异常继承自Exception类，可用于捕获和处理窗口缺失场景。

---

## 十三、术语表

**POM**：Page Object Model，页面对象模型，一种UI自动化测试设计模式，将页面元素和操作封装为对象。

**UI Automation**：微软Windows UI Automation API，用于访问Windows应用程序的UI元素。

**FlaUI**：一个。NET UI自动化框架，封装了UIA2和UIA3 API。

**MCP**：Model Context Protocol，模型上下文协议，用于AI模型与应用的数据交互。

**LLM**：Large Language Model，大语言模型。

**键鼠模拟器**：一种硬件设备，通过物理方式模拟键盘鼠标输入，比软件模拟更难被检测。

**依赖注入**：Dependency Injection，一种软件设计模式，用于实现控制反转（IoC）。

**FlaUI** 是一个成熟的。NET UI自动化框架，封装了UIA2和UIA3两种UI Automation API，提供了更友好的面向对象接口。项目主要使用UIA3进行UI元素定位和操作。

**OneOf** 是一个优雅的多类型返回值库，类似于F#的Result类型，支持在多个类型中选择一个作为返回值。在SDK中广泛用于支持单参数和数组参数的可选接受。

---

## 附录：快速参考

### A. 初始化代码模板

```csharp
// 方式一：内部依赖注入
var serviceProvider = WeAutomation.Initialize(options =>
{
    options.DebugMode = true;
});

// 方式二：外部依赖注入（如已有DI容器）
WeAutomation.Initialize(services, options =>
{
    options.DebugMode = true;
});
```

### B. 获取微信客户端

```csharp
using var clientFactory = serviceProvider.GetRequiredService<WeChatClientFactory>();
var client = clientFactory.GetWeChatClient("微信昵称");
```

### C. 发送消息

```csharp
await client.SendWho("好友昵称", "消息内容");
```

### D. 监听消息

```csharp
await client.AddMessageListener("好友昵称", messageContext =>
{
    // 处理消息
    messageContext.SendMessage("自动回复内容");
});
```

### E. 发送文件

```csharp
await client.SendFile("好友昵称", @"C:\path\to\file.txt");
```

### F. 获取好友列表

```csharp
var friends = client.GetAllFriends();
```

### G. 朋友圈操作

```csharp
client.OpenMoments();
var moments = client.GetMomentsList(20);
client.LikeMoments("好友昵称");
client.ReplyMoments("好友昵称", "评论内容");
```
