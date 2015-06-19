Welcome to the democratic-resolution wiki!

**拓扑**
big topo: 1-8-16-128
1:   1
8:   2 3 4 5 ... 9
16:  10 11 12 ... 25
128: 26 27 28 ... 153

其中Athens里用的拓扑，为测试方便，先用1-2-4-8结构的完全二叉树，ToR交换机上分别能放置16台VM

small topo: 1-2-4-8
1:  1
2:  2 3
4:  4 5 6 7
8:  8 9 10 11 12 13 14 15

**变量定义**
req: request(一次propose只有一个request)
link_bw[i]: 在一次request中，第i条边的目前被占用带宽
all_links_bw[i]: 第i条边总共被占用的带宽
implement[i]: 在一次request中，当前控制模块的策略部署方式 
rack[i]: 第i个rack目前总共被占用的VM数量；如果不在最底层，则表示对应子网里总共所含有的VM数
proposal:控制模块提出的策略(int all_links_bw[], int rack[], int implement[]);

**propose**
void FTM.propose(pair<int, int> req, int all_links_bw[], int rack[] );
propose()-->不返回值，但是将proposal的内容(int all_links_bw[], int rack[], int implement[])存放在各个类里
void CBM.propose(pair<int, int> req, int all_links_bw[], int rack[] );
void GBM. propose(pair<int, int> req, int all_links_bw[], int rack[]);

**evaluate**
float FTM.evaluate(pair<int, int> req, all_links_bw[], int rack[], int implement[]);
float CBM.evaluate(pair<int, int> req, all_links_bw[], int rack[], int implement[]);
float GBM.evaluate(int link_bw[]);
int SRM.evaluate(int implement[]);
evaluate()-->return value-->int/float

**voting methods**
int Vote.Voting(struct table, int k)；(k代表第k种场景的voting method)
return winner(int)

**任务分配**
制表阶段--王：Athens+FTM+CBM+整合模块
制表阶段--唐：Athens+GBM+SRM+优化
用表阶段--简：Athens+Voting+测试数据
