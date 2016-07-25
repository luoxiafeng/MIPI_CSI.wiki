# 作用
这个模块的作用就是负责与外部的D-PHY进行对接.我们可以看到APB总线是个标准的接口,在mipi-csi2模块中将apb总线进行例化来访问其中的寄存器.
同样的,如果外部的D-PHY给mipi-csi2的core提供时钟,则也需要实例化一个类似apb的模块.而我们的adapter就是这样的一个模块.其中的时钟rxbyteclkhs就类似apb总线中的pclk.

# 模块的定义
`module  DWC_mipi_csi2_host_phy_adapter(`
 `input    wire                       rxbyteclkhs,                 `
 `input    wire                       rstz,`
 `input    wire [(`LANES*8-1): 0]     rxdatahs,`
 `input    wire [`LANES-1    : 0]     rxvalidhs,`
 `input    wire [`LANES-1    : 0]     errsotsynchs,`
 `input    wire [`LANES-1    : 0]     stopstatedata,`
 `output   reg[(`LANES*8-1)  : 0]     lanedata,`
 `output   wire [`LANES-1    : 0]     laneenable,`
`)`

module  DWC_mipi_csi2_host_phy_adapter(
 input    wire                       rxbyteclkhs,                 
 input    wire                       rstz,
 input    wire [(`LANES*8-1): 0]     rxdatahs,
 input    wire [`LANES-1    : 0]     rxvalidhs,
 input    wire [`LANES-1    : 0]     errsotsynchs,
 input    wire [`LANES-1    : 0]     stopstatedata,
 output   reg[(`LANES*8-1)  : 0]     lanedata,
 output   wire [`LANES-1    : 0]     laneenable,
)
从这个模块的信号来看，也就是说，mipi-csi的adapter适配器就是用来判断lane是否使能，如果使能则返回有效数据。如果没有使能，则返回的有限数据全部是0.很明显，一个lane的数据是8bit。


