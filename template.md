<view class="config-listheader">
		报表图表组件
	</view>

	<view class="charts-container">
				<uni-collapse ref="collapse" accordion :border="false" v-model="value">
					<uni-collapse-item title-border="none" :border="false" v-for="(item,index) in configlist" :key="index">
						<template v-slot:title>
									<uni-list>
										<view class="app-box-list">
										<view class="app-box">
										<svg class="applistAppIcon" aria-hidden="true">
											<use :xlink:href="item.appIco"></use>
										</svg>
										
										</view>
										{{item.appName}}
										</view>
<!-- 										<span>
										{{item.appName}}
										</span> -->
									</uni-list>
						</template>
						<uni-collapse class="childgrop" ref="collapse1" v-if="item.boards.length>0" accordion v-model="value1" :key='times'>
						
							<uni-collapse-item :title="itemboards.bname" :style="parseInt(value1) === parseInt(indexboards)?'height:'+(itemboards.charts.length*42+49+49)+'px':'height:49px'" v-for="(itemboards,indexboards) in item.boards" :key="'boards'+indexboards">
								<view class='echarts-ul'>
									<view class='echarts-li' v-for="(itemcharts,indexcharts) in itemboards.charts" :key="'charts'+indexcharts">
																			
										<uni-row class="demo-uni-row">
												<uni-col :span="2">
													<i class='el-icon-data-line ehcolor'></i>
												</uni-col>
												<uni-col :span="20">
													{{itemcharts.title}}
												</uni-col>
												<uni-col :span="2">
													<i class='el-icon-circle-plus ebcolor'></i>
												</uni-col>
										</uni-row>
									</view>
									<view class='echarts-li'>
																			
										<uni-row class="demo-uni-row">
												<uni-col :span="2">
													<i class='el-icon-data-line ehcolor'></i>
												</uni-col>
												<uni-col :span="20">
													总统计1
												</uni-col>
												<uni-col :span="2">
													<i class='el-icon-circle-plus ebcolor'></i>
												</uni-col>
										</uni-row>
									</view>
								</view>
							</uni-collapse-item>
							
						</uni-collapse>
					</uni-collapse-item>
					
				</uni-collapse>
	</view>
	</view>