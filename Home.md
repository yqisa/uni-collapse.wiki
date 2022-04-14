Welcome to the uni-collapse wiki!

1.需求

使用uni-collapse组件支持三级及三级以上嵌套实现多级面板

2.场景

实现多级文件夹及多级数组的菜单

3.实现方式

uni-collapse多级嵌套

4.遇到的问题

uni-collapse-item内嵌套的下级uni-collapse展开后整体dom高度无法撑开。导致下级uni-collapse内的uni-collapse-item被遮挡。

5.解决方法

    给子级uni-collapse下的uni-collapse-item加上动态高度，高度计算等于下级元素长度*元素高度即可 如:style=itemboards.charts.length*42。此处别忘了加上元素自己高度。
    看到这里就应该想到了高度怎么还原呢？因为是类似于手风琴的效果，展开收起或者切换其他分组都该收起高度，故:style="parseInt(value1) === parseInt(indexboards)?'height:'+(itemboards.charts.length*42+100)+'px':'height:50px'" v-for="(itemboards,indexboards) in item.boards"。此处value1为二级uni-collapse的v-model

6.切换了当前层下级的状态依然存在导致的高度不对问题处理

类似于手风琴的效果，切换时监听还原状态即可。
watch:{
	value:{
		handler(val,v){
			if(val&&val!=''){
				this.value1=''			
			},
			 deep:true
			},
}
还原后却dom内并未生效 无论怎么切换分组后下级的分组还是展开。这里可以看到多级uni-collapse下的dom并没有双向绑定成功

所以加上key来触发一次加载
watch:{
	value:{
		handler(val,v){
			if(val&&val!=''){
				this.value1=''	
                                this.times=new Date().getTime()		
			},
			 deep:true
			},
}
给代码内的v-model='value1'的uni-collapse-item加上即可
:style='...' :key='times'

7.至此完美使用

拿代码取余下几个文件<template><css><script>