# = = 1先看模块的信号定义
module   DWC_mipi_csi2_host_pkt_buffer(                                                                    
input    wire                        rstz,
input    wire                        laneclock,
input    wire [`LANES*8-1 : 0]       lanedata,
input    wire[`LANES-1 : 0 ]         laneenable,
input    wire[`LANES-1 : 0 ]         phy_enables,
output   wire[31 : 0]                data,
output   wire[7  : 0]                xbyte1l,
output   reg                         header_en,
output   wire                        worden
);

