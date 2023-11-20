Welcome to the Kubernetes-Operator-2020-English2Chinese wiki!  
# CHAPTER 1 - Operators Teach Kubernetes New Tricks    
  
Operator是一种打包封装、运行和运维管理K8应用的方法。一个K8应用不仅能够部署到K8上，还要能够利用K8的基础平台和工具协调一致的管理运维应用本身。  
Operator是建立在K8抽象层之上的，能够自动的运维由它管理的软件的全生命周期的工作。由于Operator是对K8的一种功能上的扩展，所以它以标准的社区开发方式提供应用本身的自动运维的方案。对于应用开发者来说，Operator可以更好的提供底层基础服务的部署和运维工作。对于基础架构工程师来说，Operator能以一种统一标准的方式在不同的K8集群上分发交付自己的软件系统，减轻了很多繁琐的冗余的工作负担。  
## How Kubernetes Works  
K8可以自动管理stateless无状态的应用，比如静态Web服务。因为无状态，任何服务的实例进程都可以被替换。因为任何服务都不保留状态信息，也不存储输入数据和任何形式的其他数据，所以在其出现问题时，就可以简单的被相同其他副本替换掉。这就是K8 Replica管理副本应用的一般方法。  
K8集群就是由一些叫做Nodes的计算节点构成。一套k8集群部署工作在一个或多个nodes上。对于K8来说，最基本的应用工作单元是Pod。一个Pod是由一个或多个容器加上外部网络、存储和共享内存构成。  
一套K8系统主要有两部分构成，一个是控制平面，一个是提供计算资源的工作平面组成。控制平面提供资源的管理调度和对外API接口，工作平面或叫数据平面是承载处理管理平面任务之外的其他应用负载。  
一般情况下，控制平面的工作机制是，实时的循环检测对比应用的实时状态和其被定义的预期状态，如果状态不一致，K8会自动采取必要的自动操作使其状态符合预期。Operator也是在此功能上的一种对K8的扩展。如下图  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/b729a6f9-0f88-400c-bdfa-18ec16d83bb7)
  
## Example: Stateless Web Server  
我们考虑有如下一套K8集群运行了单副本的stateless Web服务  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/358db69e-1e9d-45f0-ac16-fa6bbcf7535c)
  
当我们想扩展其为三副本的时候，K8就会根据三副本的新配置自动进行扩容操作，如下  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/ad7928c0-c0d2-47d6-878d-4c4704a2cc45)
  
当我们删掉其中一个副本模拟软件服务故障的时候，K8会自动尝试进行副本替换修复操作  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/ae20830d-5aa8-4e0f-9ef5-b627bd6e71fe)
  
## Stateful Is Hard  
大多数应用都是有状态的。它们有自己的特殊启动方式、组件依赖关系和配置文件等。也需要存储关键信息和数据，也需要时刻维护集群的某种状态一致等。每个应用都有自己的特殊性，很难采用统一的方式来实现有状态服务的自动维护工作，类似无状态那种操作。这也是为什么会出现Operator这种扩展能力的需要的原因。  
## Operators Are Software SREs  
SRE 是一套运行大型系统的模式和方法论。最早起源于Google，实践人员需要采用这些管理思想，通过编写自动化管理工具去实现软件管理的自动化。这样软件开发团队就可以有更多的时间和经历维护软件本身提高软件质量。  
Operator就像是SRE工程师一样，可以自动的管理你的应用。可以理解为将运维经验编码进程序中。Operator可以管理数据库集群，它知道应用配置的细节，知道如何安装部署数据库集群，在部署之后进行有效的监控管理，能够在故障的时候进行自动的数据备份，故障恢复和升级软件版本。应用管理者可以使用K8的kubectl和其他标准的工具去操作Operator和你管理的应用本身，因为Operator是K8的一种高级扩展。  
## How Operators Work  
Operators 以扩展K8控制面和API的方式工作。最简单的，Operator会向K8 API添加一个Endpoint，这个叫做custom resource(CR),于此同时也会在控制面部署一个组件，用来监控和管理用户自定义的Application，Operator控制面组件会基于Application的状态采取我们编程的指定操作。如图：  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/32e2775b-afd0-4552-8db5-d5b50e80ffce)
  
## Kubernetes CRs  
CR是K8 API的一种扩展机制。CR是由CRD定义的。CRD是CR数据定义的一种Schema。与标准的API不同，CRD扩展的API不会出现在其他未定Operator的集群上。只有加载了CRD的K8集群上才有我们新定义的CR。CR提供了一个Endpoint，可以通过它来读写结构化的数据。管理者可以像管理其他标准resource时候使用的kubectl和其他标准工具去管理自定义的CR。  
## How Operator Are Made  
K8对标准的资源resource能够监控其状态，保证状态与预定义状态的一致，如果不一致将采取标准的操作进行一致化。Operator是这种工作模式的一种扩展，针对特殊的应用进行操作管理。Operator是自定义的K8控制面组件，它监控CR的状态，并确保状态一切正常。  
making Operator意味着，需要创建一个CRD（前文说道，CRD用来定义创建CR的，CR才是管理者或用户需要的基础服务系统，比如数据库等），并编程实现一个监控循环来时刻管理CR的状态。Operator承接一切对应用的管理工作，具体的话，包括扩缩容应用、版本升级、甚至是Node的内核模块的管理等。  
## Example：The etcd Operator  
ETCD是一个轻量级的Key-Value集群数据库。通常需要有一定经验的管理员去运维管理。需要知道：  
> * 如何加入一个新节点到集群，如何配置其endpoint，挂接外部存储，配置集群感知
> * 备份集群数据和配置  
> * 升级数据库软件到新版本  
Operator需要实现以上管理操作。并时刻监控集群的状态是否和预期相一致。  
## The Case of the Missing Member  
下面我们举个实际的例子，Operator和ETCD集群POD  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/12b5b1de-83cb-4f32-9596-a59b56ceccc8)
  
基于以上集群，我们手动删掉一个数据库Node，这样会触发Operator进行修复重建动作，一般的k8对这个Failure是不能恢复的，所以我们采用了Operator的方式进行ETCD的维护。Operator会创建新的Etcd节点，并适当进行自动配置，创建Endpoint,并引导集群识别添加这个新Node。  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/63f65e03-6591-49fc-a46d-1853f6d6bd80)
  
在Operator操作ETCD数据库期间，ETCD自己的API对外仍然是可用的。要知道，Operator恢复ETCD数据库的node其实是一个比较复杂的维护操作。  
  

***

# CHAPTER 2 - Running Operators  
## Running a Simple Operator  
如果已经有了可用的K8集群并能够访问，就可以部署Operator了。  
### A Common Starting Point  
这里依旧用ETCD作为入门案例，通过这个简单的事例，你将深入了解Operator的原理。部署配置ETCD集群之前有管理员来完成的工作，以及后期的运维和升级，这里都有Operator全权负责。  
下面将介绍ETCD Operator的部署，之后用其创建ETCD集群，之后再学习通过Operator进行故障恢复和版本升级（再次过程中，ETCD本身是正常对外提供服务的），最终我们将看到Operator是如何自动管理其负责的CR的整个软件系统的生命周期的。  
### Fetching the etcd Operator Manifests  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/5480f97b-9fd3-4204-95f1-72e6ee9e9ed6)
### CRs：Custom API Endpoint  
一个CRD就是一个YAML Manifest文件。CR就是一个命名的K8 API Endpoint。  
#### Creating a CRD  
CRD定义了一个CR实例内部的类型和值。下面看一个“EtecdCluster” CR的实例。由etcdclusters.etcd.database.coreos.com这个CRD来定义的。  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/54189539-cdb3-4fc4-bbbe-d791900123d4)
  
这个CRD定义了CR的API Endpoint（就是CRD metadata:name部分），以及CR的短名称和Nick-name。  
部署CRD的命令 “kubectl create -f etcd-operator-crd.yaml”  
检查CRD的命令 “kubectl get crd”  
这个CRD定义了，一个在'etcd.database.coreos.com' group下的，版本为'v1beta2'的，Kind为'EtcdCluster'的CR（用户自定义资源）。  
### Who Am I：Defining an Operator Service Account  
TBD  
### Deploying the etcd Operator  
Operator是一个运行在POD里的用户自定义控制器，它监控EtcdCluster CR。Manifest文件'etcd-operator-deployment.yaml' 列出了Operator Pod的部署配置，包括Operator需要的容器Image。需要注意的是，它并不包括对etcd cluster的定义配置。一旦Operator开始工作，你就可以提交Etcd Cluster的定义给Etcd Operator了。  
### Declaring an etcd Cluster  
之前，你已经通过CRD定义了一种新的resource资源，即‘EtcdCluster’。现在也有了监控EtcdCluster resource资源的Operator，你已经可以声明一个EtcdCluster了。开始吧，需要提供两个必要的etcdcluster spec信息（这部分信息是Operator可以识别的，并作为Operator的必要输入数据）：1）size, etcd集群的Node数量。2）version, etcd数据库软件的版本。  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/ee24152c-e0f0-4af4-be8d-5af067942b36)
  
这里自己简单总结一下，Operator实现了对自定义资源的监控管理的Controller控制器，CRD是对CR的声明以及定义CR的API endpoint, CR才是最终要被监控和管理的实际软件系统比如这里的ETCD数据库集合。  由此，我们就可以通过CRD定义的API Endpoint来直接查询获取EtcdCluster的配置和状态了。  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/22820f03-3af8-4365-bd5b-9a6dda32107c)  
  
### Exercising etcd  
目前ETCD数据库集群已经正常启动运行了。Etecd Operator在etcd的Namespace下创建了DB Service。  
同时Operator也会自动构建服务名称，方法是在CR定义文件中的etcd 名称后面加上'-client', 监听的端口一般是2379。  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/a9d8cf80-f9fc-4232-8573-c39ef6d6e0d4)
  
其实Operator还会创建另一个Service，即‘example-etcd-cluster’,这个是给etcd数据库集群成员node来使用的，上文创建的是Etcd数据库对外API服务给Client端来用的。  
通过API如何访问数据库：  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/79db7630-1a73-4484-9b96-a905062a9955)
  
### Scaling the etcd Cluster  
通过编辑更改'etcd-cluster-cr.yaml'里的size参数，就可以对集群size进行Scaling操作。  
### Failure and Automated Recovery  
Operator会像数据库管理员一样去监控集群的状态，发现异常，并自动进行替换异常节点，修复问题。可以理解为Operator是Admin工程经验的编程实现。  
Operator对有状态应该的管理维护操作类似于K8对无状态服务，表面动作或流程上很相似，但是内部增加了更复杂的操作细节。Operator在对应用的升级扩容等方面也有很大帮助。同时你也应该知道，这些功能并不是与生俱来的，需要在有管理经验的前提下，并进行编程实现，这样才能让Operator真正达到我们想要的效果。  
### Upgrading etcd Cluster  
TBD  
### Cleaning Up  
TBD  
## Summary  
Etcd客户端一般都会通过Etcd API对其进行访问操作和使用。Operator则实现了数据库的管理维护自动化，确保对外提供一个高可靠的数据库服务。  
一般情况，Operator都会遵循一个基础模式，即在CR中定义应用的预期状态，Operator实现的Controller去保证实际状态与预期状态的一致性。  
  

***
# CHARPTER 3 - Operators at the Kubernetes Interface  
Operators扩展了K8的两个重要的概念，1）resources资源，2）controller控制器。K8的API有一个功能机制，即CRD，可以通过它来定义新的resources。  
  
## Standard Scaling：The ReplicaSet Resource  
对于ReplicaSet，有三个基础的配置，一是POD列表，二是副本数量，三是创建新POD需要的模板参数。  
在K8的控制平面，ReplicaSet控制器，用来管理属于ReplicaSet的所有Pod。ReplicaSet控制器会根据用户请求创建ReplicaSet，并监控其隶属的POD的状态，保证数量的一致。  
ReplicaSet控制器对POD的操作都是通用的，比如新建或删除，控制器并不知道也不应该知道每个应用的起停具体流程，因为控制器是要求设计为通用的。  
但是，Operator是与应用紧密相关的，所以它包含了归其管理的应用CR本身，也包含了相应的应用管理控制器。Operator应该了解具体应用的必要细节信息，比如如何启动，扩缩容、恢复机制等。  
  
## Custom Resources  
CR扩展了标准的K8 API，它也包含一个或多个定义配置参数，跟默认的资源类似。CR也有结构化数据（可以理解为用kubectl describe出来的那些结构化信息，也可以理解为是一个K-V的配置文件的东西，下面也将对比CR和ConfigMap，之后我们可能有更深刻的理解），API Server同时对外提供Endpoint的API暴露对数据的读写功能，与操作其他默认资源是一样的效果。用户通过编写CR的manifest Yaml文件来创建CR。但是CR Yaml的格式和内部属性参数的定义是由CRD这个Schema来声明的。  
### CR or ConfigMap  
按照上文所述，CR跟ConfigMap似乎有相似之处。但是它们还是有所不同的。  
ConfigMap更多的是保存应用的配置文件，或某些必要的数据信息，这些信息是应用本身会去读写或写入的，一般以本地文件的形式跟加符合应用的设计和使用习惯，并不会通过API去操作获取，比如应用运行需要的环境变量那些。  
K8提供CR来表示API里新对象的集合。CR可以由标准的K8 Kubectl等工具来创建和访问，它符合K8的规范，比如.spec和.status. 同时CR由自定义控制器来自动监控和维护。  
  
## Custom Controllers  
CR是K8 API 数据库中的一些条目记录，能够被创建、访问、更新和删除（使用kubectl）。单纯考虑CR本身，它只是数据的集合。为了提供对外管理应用进程的API，还需要实现特定的管理类代码。  
我们已经了解了标准的ReplicaSet控制器了。编写Operator, 提供管理应用的对外API，你需要首先创建一个控制器实例。这个控制器来监控管理应用的运行状态一致性。每一个Operator可以包含一个或多个自定义控制器来完成必要的管理工作。  
  
## Operator Scopes  
Operator即可以部署在某个Namespace下，也可以是全局部署。  
### Namespace Scope  
### Cluster-Scoped Operator  
## Authorization  
## Summary  
Operator是K8的扩展。构建在K8的核心概念之上。这样可以使我们的应用更加兼容我们的底层环境和平台，应用的设计模式也更加合理。甚至Operator也可以实现用来管理平台本身的一些能力。  

***
# CHARPTER 4 - The Operator Framework  
Red Hat Operator Framework简化了Operator的创建和发布工作，它提供了一套SDK，简化了很多相关的开发工作。同时它还提供了Operator的部署和管理能力。Operator Lifecycle manager(OLM)是一个Operator，用来安装、管理、升级其他Operator的。Operator Metering是一个度量系统，用于计量Operator使用的系统资源大小。  
## Operator Framework Origins  
Operator SDK构建在K8的controller-runtime之上，是一套软件库提供了K8 控制器的基本功能，用GO语言编写。Operator Framework除了SDK，还有OLM和Operator metering两个功能。SDK和RH Operator Framework都是开源的。  
## Operator Maturity Model  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/4d0acb5a-c912-4088-9c7f-a2f010051bee)  
这是我们开发Operator应该遵循的循序渐进的开发方式。  
## Operator SDK  
Operator SDK是一套用于架构、创建和部署用的工具集。同时，SDK也为Helm Chart和Ansible Playbook提供适配支持。第6章将介绍Adapter部分，在第7章中，我们将学习如何实现用GO和SDK Tool去实现基本的应用管理自定义Operator。  
### Installing the Operator SDK Tool  
Operator SDK主要围绕operator-sdk这个命令行工具来实现，其用来创建Operator。该SDK提供了一个标准的Operator项目开发模板，该模板已经包含了开发基本的K8 API控制器所需要的GO框架代码，以及特定于应用的Handler框架。同时该工具还提供创建Operator并打包进Linux容器的方法，以及支持创建Operator在K8上部署要用到的YAML-format manifest文件的生成。  
#### Binary installation  
从Kubernetes SDK repository下载相应的operator-sdk  
#### Installing from source  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/ff33c4ab-78d1-4118-8bd8-708a003790e5)
  
## Operator Lifecycle Manager  
Operator是管理应用的，OLM是管理Operator的。OLM本身也是一种operator,它把Operator作为自己运维管理的对象，也是通过API的方式，有自己的自定义resoruce(即被它管理的Operator)以及自定义控制器。也就是说Operator本身也是可以通过标准的K8工具和扩展的API这种方式被管理的。  
## Operator Metering  
Operator metering是一个用于分析Operator使用K8资源情况的系统。比如CPU、memory和其他资源利用等。也可以用来度量应用使用资源的情况。  
> * Budgeting  
> * Billing  
> * Metrics aggregation  
## Summary  
本章介绍了Operator framework三个组件。Operator SDK用于构建、开发Operator；OLM用于发布、安装和升级Operator；Operator metering用于对Operator资源使用和performance进行度量。  
目前已经学习到了Operator-sdk 工具的安装方法，已经了解了构建Operator要用到的主要工具。  

***
# CHARPTER 5 - Sample Application：Visitors Site  
一般生产级的应用都比较复杂，尤其是基于容器的产品，应用本身可能有多个组件构成，不同组件的配置和安装都需要独立繁琐的工作流程，也很容易出错。这个场景下Operator就很适合做这类重复且流程化的工作，并能保证操作的正确性。  
一个简单的‘Hello world’应用并不能很好的体现出Operator的作用，但是能帮你较好的理解Operator的能力。所以我们需要一个适当的应用来学习理解Operator。  
下文我们将引入一个Visitors Site 应用。从而体验如何通过Operator去部署该应用，并且尝试用Operator提供的不同方法去部署（Helm、Ansible、Go），从而体验一下各自的优缺点。  
## Application Overview  
Sample应用‘Visitors Site’的基本功能就是记录访问者的基本信息，在每次刷新时候也同时记录访问者信息和时间戳等，如下是例子  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/b8031b29-2872-43e6-b7a0-f83d7aa5f006)
  
这个Sample本身很简单，有传统的三层架构，Web前端、API接口层和后端数据库（MySQL）。每个功能组件都运行在一个独立的容器中。数据库数据也并不会落盘。是个简单的例子，主要是看一下它的部署和组件容器间的交互。  
## Installation with Manifests  
每个Web组件都需要两个K8的resource资源  
> * Deployment  
>   包含创建容器的必要信息，如Image，端口，特殊配置参数等  
> * Service  
>   即K8原生SVC的概念，在后端业务前做负载均衡的  
最后一个是，需要一个resource用来保存数据的授权认证信息的，通过它来启动初始化数据库，以及之后的数据访问。  
此外，有些配置信息是需要在组件间共享一致的，比如前端需要知道后端数据库的访问Name，连接地址等，才能确保前后端能够互通，相互协作。  
## Deploying MySQL  
Secret配置文件（提供访问数据库的用户名和密码）  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/a0cef4ef-16dc-44f7-a875-2c11df4bccd5)
  
下面是部署数据库deployment的Manifest文件例子  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/c5276de1-73d9-4933-a504-b5f8334d091a)
  
以上文件会创建数据的容器，完成数据的部署工作。但是我们仍然啊需要前端的ingress来访问数据库，所以还需要SVC，下面是SVC的配置Manifest Yaml。  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/d4a4e6ce-9349-4855-b3a8-bf8ca3083e3f)
  
## Backend  
与数据库部署方式一直，Backend也需要一个deployment和一个SVC，配置如下  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/ace97e18-5ccd-4a63-8934-6c84fedde2d8)
  
采用容器的方式部署好处，在之后的扩缩容阶段，Operator可以很容易的去自动化实现管理。  
下面是Backend SVC的配置  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/d81eaedc-31b8-47c2-8535-b6308012b90f)
  
## Frontend  
下面是创建前端的配置文件  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/f2a84339-4502-4843-b8b4-5e2512b5c1c2)
  
下面是其SVC的配置  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/106c37dc-6440-4de9-9951-bf036c126569)
  
## Deploying the Manifest  
## Accessing the Visitors Site  
## Cleaning Up  
## Summary  
以上内容涉及K8的操作，这里不做详细翻译。  
***

# CHAPTER 6 - Adapter Operators  
如果从头开始写Operator是一件复杂的工作。你必须要创建CRD为end user指定接口endpoint API。K8的控制器编写也要符合Operator的特殊工作逻辑，同时也要保证自定义控制器能够对接入K8集群并接受相应的事件通知等。Role和account等信息也是必须的。Operator以容器的方式工作，所以创建对应的Image也是必要的。  
已有的一些开源项目已经为上文的需求做了一定的前期铺垫和技术支持。比如Helm项目，允许用户通过格式化的文本文件定义应用集群的资源以及将它们用Helm自己的工具进行部署。Ansible也是一个比较流行的工具，可以通过自动化脚本完成重复性很高的部署和配置resource的工作。以上这两个工具都比较流行，但是可能在为应用创建Operator方面还是有所欠缺。  
Operator SDK采用‘Adapter Operator’的方法解决了以上的问题。通过命令行的方式，SDK会在Operator中自动生成必要的代码去运行Helm或ansible。这也就帮你快速的从自动化脚本运维的角度迁移到Operator的工作模式上，避免了很多重复性的开发工作。优点如下：  
> * 通过CRD提供统一的接口，不论底层是Helm、Ansible还是GO  
> * 允许Helm和ansible去利用OLM提供的Operator部署和运维的优势  
> * 支持在Operator仓库中托管这些解决方案  
本章将学习使用SDK去构建和测试Adapter operator去管理之前介绍的Web应用  
  
**Custom Resource Definitions**  
CRD允许你创建跟应用程序相关的特定resource资源。使用标准的K8 API就能与这些资源进行交互从而去部署和配置应用。  
CRD是用来描述什么是CR的定义声明文件。尤其，CRD还定义了允许配置的参数值以及期望的输出是怎样的。  
在之后的案例中，但一个新的Operator project被SDK创建时，一个CRD同时也会被自动创建。在project创建过程中，SDK要求用户输入一些必要的CRD信息。  
> * CRD中要给出CR的类型的值，字段是Kind，对应的值就是将来创建CR时候需要给的具体名称。  
> * CRD中要给出api-version的值，这个值包含了CRD的group和Version，这个值在之后创建CR的时候也会用到。  
>   回想之前etcd案例时候见过的‘--api-version=etcd.database.coreos.com/v1beta2’  
以上提到的kind和api-version在之后创建CR的时候都会用到。  
## Helm Operator  
Helm是熟知的K8包管理器。使用它可以让部署多组件应用更加简单，但是当需要同时部署多个应用的时候，人工操作还是比较耗时费力的，这时就需要用到Operator。  
Helm Chart中封装了构成应用需要用到的所有resource资源，比如Deployment和SVC等。Chart支持配置变量，因此你可以通过外部参数变量定制化应用，而不需要修改Chart本身。这些配置变量统一在‘values.yaml’的文件中。Helm Operator可以通过不同的values.yaml配置，部署不同的配置的应用。  
当带着参数‘--type=helm’运行Operator SDK时，SDK会自动为Helm Operator创建controller控制器。你需要提供Helm Chart就可以，之后Helm Operator会监控新CR，一旦有CR被创建，Helm Operator将从CR的预设参数值(比如已经存在的Helm Chart包中的Values.yaml)产生Operator自己要用的Helm Values.yaml文件（在SDK创建框架的某个特定路径下）。之后Operator会根据Values.yaml的配置去创建应用本身。  
SDK提供了两种方案去构建基于Helm的Operator：  
> * 在Project创建过程去在Operator Project代码中去构建一个空的Helm Chart框架  
> * 在Operator创建时，指定一个已经存在的Chart，创建过程将使用它来产生Operator  
### Building the Operator  
SDK命令会为新的Operator创建一个空的项目框架（包括一些必要的文件），这些文件包含了所有创建controller控制的必要代码部分，同时产生的controll控制器会使用提供的Helm Chart去请求CR。  
#### Creating a new chart  
为一个新的Helm Chart去创建一个Operator框架，要使用‘--type=helm’参数。下面的例子为之前的Web应用，创建了一个基础的Helm Operator  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/988d4491-4176-4c7c-8566-07f57a506bf6)
  
这条命令用于创建Operator，前面的参数是Operator的名字，后面的参数是用来产生CRD的参数值，这些值在之后创建CR Manifest的时候也要用到。  
这条命令创建了Operator同名的文件夹路径，路径下包含了必要的Operator代码文件等  
**deploy**  
> 这个路径包含了用于部署Operator的所有必要文件，比如Operator deployment文件、RBAC文件，还包含了自动创建的那个CRD文件。  
**helm-charts**  
> 这个路径下包含了Helm Chart的框架文件。这些文件的大体上跟用Helm CLI创建的框架文件类似，同时也包含了Values.yaml这个文件。这个路径下的Chart都是未来Helm Operator需要运维管理的CR的软件包文件。  
**watches.yaml**  
> 这个文件主要是做映射，将CR和Helm Chart进行mapping映射  
到此为止，实现Chart的基础环境已经准备好了。  
#### Use an existing chart  
使用已有的CHart去创建Operator与之前的很类似，除了用‘--type=helm’参数外，还有其他一些参数：  
**--helm-chart**  
> 告诉SDK在创建Operator时候采用已有的Chart  
**--helm-chart-repo**  
> 配置一个Chart远程仓库地址  
**helm-chart-version**  
> 告诉SDK去获取chart的哪个版本  
下面将介绍如何通过已有的chart构建并初始化Operator，采用之前Web的例子：  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/50afcc5a-e86c-4531-8b34-4dd2b974df0c)
  
SDK使用Chart中values.yaml中的值去产生CR的某些配置参数  
SDK创建的CR会出现在‘deploy/crds’中，里面的某些参数值就是来源之前的values.yaml.  
### Fleshing Out the CRD  
生成的CRD不包含特定输入值的详细信息和CR状态值。  
### Reviewing Operator Permissions  
生成的deployment文件包含Operator的role文件，该文件是用来链接K8 API用。  
### Running the Helm Operator  
Operator一般以容器镜像的方式交付。但在开发和测试的时候，往往简单的把它跑在集群之外进行开发测试等工作。在这种场景下，需要在Operator项目的根路径下，运行所有的命令即可：  
> 1. 创建一个Watches文件，这个watches.yaml需要链接到一个Helm Chart放置的特殊路径下。比较明智的选择是把这个路径安置在Operator部署的地方。在image创建的过程需要拷贝Chart到必要的路径下。这个watches.yaml在operator运行在集群外的场景下也是需要的。所以需要人工确保Chart能够在那个路径下找到。  
最简单的方式就是直接拷贝已有的watches.yaml，它位于Operator项目的root下。  
cp watches.yaml local-watches.yaml  
在local-watches.yaml中，编辑chart字段，设置为Chart所在的绝对路径。  
> 2. 使用kubectl 在集群中创建CRD  
kubectl apply -f deploy/crds/*_crd.yaml  
> 3. 一旦CRD创建完成，用下面的SDK命令启动Operator  
operator-sdk up local --watches-file ./local-watches.yaml  
以上命令会产生一个Operator进程，这个进程跟将其运行在容器中的功能性是一样的。  
## Ansible Operator  
Ansible是一个大家熟悉的用于部署和配置工作的常用自动化工具。类似Helm Chart，Ansible通过playbook定义脚本功能。可重用的Roles，扩展了Ansible的客户定制化功能方面的能力。  
一个很有用的ansible roles就是K8S，它提供了跟K8集群交互的能力。通过它，我们可以编写playbook用于在K8上部署应用以及一些必要的K8 resource资源。  
Operator SDK提供了一种构建Operator的方法，创建的Operator可以在CR资源有Change的时候自动执行一些Ansible Playbook。至此过程中，SDK也会自动创建Controller控制器部分，但是需要用户自己创建Playbooks。  
### Building the Operator  
类似Helm-operator,SDK 会自动创建项目框架。但运行‘--type=ansible’的时候，项目框架中会包含Ansible role的空模板。role的名字源于CR的type name。  
下面案例给出管理Web CR的Ansible Operator的创建过程：  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/dacfaf50-6a01-4971-aefd-76d99b9239ea)
  
这个命令会产生类似helm-operator的项目文件夹结构。SDK创建了一个deploy目录，包含了CRD和dpeloyment模板的一些文件。  
也有一些不同：  
**watches.yaml**  
> * 与helm-operator 部分相同，它用于映射CR type到本地的一个特定的文件（之前是Helm-chart）。在Ansible Operator，它支持两类文件  
> > * 如果这个文件包含role定义，那么值必须指向ansible role 所在的路径  
> > * 如果playbook被指定，它必须指向palybook 文件所在路径  
> * 默认情况下，SDK会默认指向它在创建项目框架时自动生成的role路径  
**roles**  
> * 这个路径需要包含所有需要被operator 调用的role文件。SDK会在项目创建时自动为新的role创建基础模板。  
> * 如果Operator会管理多个CR，那么这个路径下将会产生多套Role目录。不同CR跟不同的Role文件的映射关系，依然是由上文提到的watches.yaml来维护记录。  
之后的工作就是自己需要编写相应的管理脚本Ansible role文件了。通过下面方法，可以看一下Web operator 的sample role  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/851554b0-63fe-44bc-9dad-a13e9dc9e60e)
  
我们可以直接用上面的sample role文件覆盖掉SDK自动生成的role文件。  
需要知道的是，在Helm Operator中，那个配置参数文件的值来自CR的spec section,由spec部分Operator会生成values.yaml文件。在ansible中，这些值也会定义在CR的配置文件中定义，但是注意的是，K8的参数格式是‘ServiceAccount’需要被Operator自动转成Ansible参数的格式‘service_account’。  
### Fleshing Out the CRD  
类似Helm Operator，你可以扩展自动生成的CRD部分，去自定义你自己的CR。  
### Reviewing Operator Permissions  
Ansible Operator也要包含一些创建的role, 用于之后访问K8 API时用。  
### Running the Ansible Operator  
在开发和测试ansible operator时候，我们同样可以运行它在K8集群之外，省去了构建和保存容器镜像等相关工作。  
在此之前，我们需要完成：  
* 安装ansible  
* 安装必要的依赖包，‘ansible runner’,'ansible runner http event emitter'  
* 编辑SDK创建的watches.yaml，关联到特定的ansible role文件路径。  
* 用kubectl apply -f deploy/crds/*-crd.yaml创建CRDs  
* 当CRD部署完成，运行下面命令:  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/ac34c2e4-bf51-4609-985a-5249f1826e97)
  
这条命令会启动Ansible Operator进行工作。  
## Testing an Operator  
部署一个CR，K8在CR有不一致时候会自动通知CR的operator,Operator会自动执行helm chart或ansible roles。SDK产生一个Sample CR的模板在'deploy/crds'路径下，或者你可以自己创建。测试大概步骤：  
* 编辑CR模板的spec字段，该部分Operator会依次来产生values.yaml。  
* 创建resource资源（在Operator的项目Root目录），使用以下命令：kubectl apply -f deploy/crds/*_cr.yaml  
* 因为上文已经运行了operator-sdk up命令，Operator已经开始工作，这里是部署Operator管理的CR，一旦CR都起来了，我们的测试就完成了。说明Operator接受了部署CR的命令，按照Operator的内部逻辑初始化并部署了自定义的CR。就说明我们编写的Operator是OK的。  
* 之后验证我们的CR（Web Visitor）是不是好用  
* 删除部署的CR，完成测试收尾工作  
## Summary  
TBD  

***
# CHAPTER 7 - Operators in Go with the Operator SDK  
采用Helm或Ansible能够快速有效的构建起Operator的基本功能，但是限制也很多。如果需要更加灵活的方式，Operator SDK提供使用Go编程的方法。  
采用GO的方式，是要比用之前的方法复杂一些的，我们归纳一些需要的步骤：  
* 创建必要的编码Code，这部分代码在K8中能让Opeartor的Controll控制器运行起来  
* 创建一个或多个CRD（根据应用的实际需求），能够提供对外的API，外部的User用户能够访问应用。  
* 为对应的CRD创建Controller控制器，去执行对应resource资源的管理工作  
* 把Operator打包进Image，创建对应的RBAC等文件  
你可以完全自己实现以上代码文件，但是Operator SDK会提供一定的帮助，能够自动创建必要的框架代码，让你有更多的精力编写核心的功能代码部分。  
本章将使用Operator SDK去构建项目框架，用GO实现Operator。  
## Initializing the Operator  
因为Operator要用GO编写，所以项目框架也是GO的。要注意的是，Operator代码必须位于你自己的‘$GOPATH’。  
SDK命令会为Operator创建必要的基础框架文件，如果命令参数没有指定特定的Operator类型（Helm/Ansible），命令将创建Go版本的Operator项目。  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/b87d5bbe-c3e9-4ee7-8ece-56c62a5d0a90)
  
SDK会自动创建名为“$OPERATOR_NAME”的路径。自动创建流程会产生Operator能够用到数百个文件。大多数文件是不需要编辑的。下文将介绍如何创建满足定制化需求的必要文件。  
## Operator Scope  
首先需要你考虑的就是Operator的Scope：是运行在某个namespace下，还是Cluster全局部署。默认是在Namespace下：  
通过修改SDK-generated Operator是可以把Namespace改到Cluster Scope。如何修改如下：  
**deploy/operator.yaml**  
> * 修改‘WATCH_NAMESPACE’变量为‘ ’
**deploy/role.yaml**  
> * 修改kind,从Role改为ClusterRole  
**deploy/role_binding.yaml**  
> * 修改kind，从RoleBinding到ClusterRoleBinding  
> * 在roleRef下，把Kind改为ClusterRole  
> * 在subjects下，添加namespace键，值为Operator POD要部署的namespace(原文add the key namespace with the value being the namespace in
which the Operator pod is deployed)  
此外，还需要修改自动生成的CRD，指定为cluster-scope:,方法如下：  
* 在CRD的spec下，修改Scope为Cluster，自带的默认值为Namespaced  
* CRD中的_types.go文件，需要添加tag // +genclient:nonNamespaced，在CR结构体之上。用来确保在之后调用Operator SDK是新的值会被使用，不被reset回默认值。  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/d86ed550-f47e-4ab0-a7a1-2fb865bf9872)
  
## Custom Resource Definitions  
你可以用SDK的‘add api’命令为Operator添加一个新的CRD。这个命令需要在operator项目的root路径下执行，下面我们为web应用手动创建一个CRD  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/1290249e-b70a-43b9-b01c-cbb825d56f28)
  
这条命令会生成很多文件。  
_deploy/crds/example_v1_visitorapp-cr.yaml_  
> 这是一个自定义类型的自动创建的CR模板，里面已经准备好了，api-version、Kind、resource name这些属性的值，我们需要做的就是填充其他必要的信息即可。  
_deploy/crds/example_v1_visitorsapp_crd.yaml_  
> 这个是CRD的一个自动生成的模板文件，里面也已经有了基础信息，需要你添加自定义的属性在里面就行。  
_pkg/apis/example/v1/visitorsapp_type.go_  
> 这个文件已经包含了基础的一些对象结构体，这些结构体能够被之后的自定义开发提供帮助。这个文件与众不同，它需要我们近些自定义编辑。  
SDK ‘add api’命令会自动帮我们创建适当的开发框架和文件，其中也包含了必要的基础代码部分，但是依旧需要我们给resource设置一些配置参数，添加CR状态的描述信息，添加必要的属性值到CRD的模板文件中以及上文提到的Go object文件中。下面将详细介绍  
### Defining the Go Types  
在*_types.go文件中（这里指的是visitorsapp_types.go），有两个结构体需要被指定：  
> * spec对象（这里指VisitorsAppSepc），必须要包含所有必要的resource资源配置属性值。每个配置值都由以下构成：  
> > * 变量的名字  
> > * 变量的GO类型  
> > * Field的名字（之后在CR中要用到的名字）  
> * status 对象（这里指VisitorsAppStatus），必须包含所有可能的值，之后Operator用来标注CR的状态时使用。  
> > * 变量的名字  
> > * 变量的GO类型  
> > * Field的名字，之后会被CR定义时使用到  
比如Visitors Site案例会用到的一些变量值（在VisitorsAPP CR中）：Size、Title  
VisitorsApp CR会用到下面的资源状态值：BackendImage、FrontendImage  
下面是visitorsapp_types.go文件的截取内容：  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/41a7405c-6074-4b7d-b369-187515ae70ee)
  
此外，visitorsapp_types.go文件并不需要修改其他的内容。  
如果修改了*_types.go文件，不要忘记做更新，通过SDK generate命令来实现：  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/7f93fc2e-bfa1-4f83-bb2c-5108401de570)
  
## The CRD Manifest  
一些附加的类型文件对Operator内部代码可能是有用的，但是对应User来说对创建resource资源可能帮助不大。  
## Operator Permissions  
TBD  
## Controller控制器  
CRD以及关联的types文件定义了内联的API，通过该API用户可以与其交互。在Operator POD中，我们需要一个controller控制器去监控空CR的状态变化。  
与添加CRD类似，需要使用SDK去创建controller控制器的框架代码。如下：  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/0d25e830-895f-4b94-9024-8b5d1755f98e)
  
就像自动创建CRD一样，这个命令也将产生很多文件。其中Controller控制器的文件，是需要我们关注和编辑的文件，其他不用人为修改。  
controller控制器的作用是保证resource的状态与预定义的期望状态一致。在Controller保证一致性的逻辑上，其还需要添加更多的监控机制。监控意味着，一旦被控对象出现了异常变动，K8需要能够通知到Controller。在Crontroller的Reconcile函数中实现了大量的Operator控制逻辑，add函数创建了watches用来触发一致性事件的产生。SDK在创建的Controller控制器中添加了两个这样的watches。  
第一个watch是对主要resource
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/5a846a88-e27b-4bb5-a806-c281e025cf6e)
资源改变的监听，这个watch会在创建Controller控制器时被用到。大多数情况下，这部分不用修改，如下所示：  
  
第二个watch,更准确的说，是一些列的watch,用来监听任何一个子资源的变化。比如，创建一个VisitorsApp主资源，同时也会附带创建很多deployemnt、SVC这些依赖的子资源。Controller控制器会创建很多Watch来监听这些子资源的状态变化。比如下面这个例子创建了两个watch,一个用于Deployment,一个为了SVC   
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/479c4284-f3da-4fee-830b-0d9dddb4ec61)
  
上面的例子中有两个地方很有意思  
* 在constructor中的Type的值，表明了K8监控的子资源的type。每个字资源类型都需要独立的watch  
* 每个字资源类型的watch的OwnerType都要被设置为主资源的type，目的是限定watch和触发K8一致性时间在主资源上发生。如果不这样，K8触发的一致性事件将在所有的SVC和Deployment的控制器上发生，不论它是不是属于这个Operator的。  
### The Reconcile Function  
Operator主要的功能逻辑体现在reconcile循环上。该循环主要保证被控对象的状态与预期的一致性。  
reconcile function返回两个对象：‘ReconcileResult’和error。reconcile的循环是否continue，取决于这个reconcile function的返回值状态。  
返回 reconcile.Result{}, nil  
> reconcile进程在无error的情况下完成，不再进行下一轮的循环  
返回 reconcile.Result{}, err  
> reconcile因为error失败了，k8会再次尝试执行循环  
返回 reconcile.Result{Requeue:true}, nil  
> reconcile无error, 但是按照参数要求，应该再次被执行循环  
返回 reconcile.Result{RequeueAfter: time.Second*5}, nil  
> 无Error，但是还要等待特定的时间后执行循环。这个功能比较有用，如果是多步骤串行的情况下，每个步骤需要按序完成，必须等待上一个步骤结束才能执行下一个步骤。比如，后端需要一个Ready的数据库，但是数据并没有启动完成，那么后端程序需要等待数据库的ready状态，如果DB启动完成，那么reconcile function就不需要进行之后的轮询操作了。  
## Operator Writing Tips  
由于应用管理的多样性和复杂性，实现一个大而全的Operator是很困难的，因此在之后我们仅仅学习构建一个相对通用的实现方案。  
由于基于Go的Operator很依赖Go K8的一些库函数，因此查看相关文档是非常必要的（https://godoc.org/k8s.io/api）。尤其，'core/v1'和'apps/v1'两个模块是要经常被用到的。  
### Retrieving the Resource  
Reconcile function首先执行的操作是获取触发reconcile请求的主resource资源。Operator SDK自动产生的代码部分如下  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/75bb8a13-eefa-4919-9e1e-d940e0ccc655)
  
被获取的实例有两个主要的部分：1）从resource Spec部分获取配置信息。2）通过Status Field设置resource资源当前状态，并传递给K8。  
除了Get函数，客户端还提供了更新resource资源值的函数。当更新一个resource状态字段的时候，你可以使用该函数去持久化这个resource状态的改变，并保存到K8。如下  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/977a6843-36a4-43f9-8395-34ac10f95636)
  
### Child Resource Creation  
在实现Operator功能中，首先一个比较通用的功能是部署必要的resource资源，能让应用运行起来。很重要的是，所有的操作都要有条理性和一致性，通过调用reconcile函数，保证resource资源创建的不会出现重复。  
一般情况下，Child resource子资源会包含deployment和SVC，但不仅限于此。要监控这些资源是否已经存在，如果不存在就要自动去创建它们。  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/8512cf1c-8a4c-4a8c-8a32-722d4eeb2e04)
  
Operator通过client客户端去请求必要的K8对象的创建来实现resource的创建工作。看一下K8 Go Client API学习一下如何初始化每个resource类型的方法。'core/v1','apps/v1'会对你有很大的帮助。  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/feb8f590-a8f4-4144-baf4-5801b787a9fd)
  
再次提醒，去参考API文档如何使用Go object 模块。  
不论子资源的类型何如，用下面Client去创建  
![image](https://github.com/tsungtao0311/Kubernetes-Operator-2020-English2Chinese/assets/60370988/16249333-86a8-4db1-b64d-617d35079c32)
  
### Child Resource Deletion  
TBD  
### Child Resource Naming  
TBD  
### Idempotency  
TBD  
### Operator Impact  
TBD  
## Running an Operator Locally  
Operator SDK提供了一种在K8集群之外运行Operator的方法。这种方法使开发者节省了创建Operator容器以及部署到K8集群的许多繁琐的步骤，加快了开发和测试的速度。虽然Operator进程运行在集群之外，但是K8也会将其视为与其他controller控制器一样的功能地位。  
测试Operator的总体步骤如下：  
> * 部署CRD。如果后期没有对CRD进行任何修改，那么只需要部署CRD一次即可。运行一下命令：  
> > $kubectl apply -f deploy/crds/*_crd.yaml  
> * 本地模式启动Operator。Operator SDK使用kubectl配置文件的授权文件去连接K8集群并挂载operator。运行的进程将以类似运行在K8上POD的效果执行其功能，并在标准的输出系统中写入相关的日志信息。  
> > $ export OPERATOR_NAME=<operator-name>  
> > $ operator-sdk up local --namespace default  
> '--namespace'参数限制了Operator运行的scope范围。  
> * 部署一个example resource资源。SDK会在创建CRD的同时，随之创建一个CR实例。它位于CRD的同级目录，也有类似的名称。  
> 在部署CR之前，请修改必要的CR Spec字段，为自定义resource资源提供必要的配置和属性，之后用下列命令部署CR  
> > $ kubectl apply -f deploy/crds/*_cr.yaml  
> * 停止运行Operator进程。简单键入‘ctr + c’。一种安全的清理终结Operator进程的方式是通过K8的finalizer机制。父进程会按照依赖关系有条不紊的清理所有对象资源。  

## Vsitors Site Example  
Operator SDK会自动创建很多文件。需要修改的文件如下  
**deploy/crds/**  
> * example_v1_visitorsapp_crd.yaml  
> > -- 这个文件包含了CRD  
> * example_v1_visitorsapp.yaml  
> > -- 这个文件定义了一个CR  
**pkg/apis/example/v1/visitorsapp_types.go**  
> * 这个文件包含了CR相关的一些参数信息，Spec和Status字段等，定义了对应的Go 对象与之对应。  
**pkg/controller/visitorsapp/**  
> * backend.go, frontend.go, mysql.go  
> > -- 这个文件包含了部署Visitors Site需要用的必要信息。包含了Deployment和services。还有一些必要的按照CR改变已有resource资源的程序逻辑部分。  
> * common.go  
> > -- 包含了确保deployment和service正常运行的通用自动运维代码部分。  
> * visitorsapp_controller.go  
> > -- Operator SDK创建了这个文件，需要为特定应用Visitors Site-specific逻辑进行修改。Reconcile方法包含了大部分要被修改的部分内容，其通过调用Operator相关的流程代码来实现reconcile相关的功能。  

## Summary  
TBD