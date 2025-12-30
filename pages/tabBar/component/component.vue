<template>
	<view class="s-container" >
	<view class="s-panel-title" >1. 容器</view>
	<view class="s-panel-h" @click="jumpTo('view')"><text>view视图</text></view>
	<view class="s-panel-h" @click="jumpTo('scroll')"><text>scroll滚动视图</text></view>
	<view class="s-panel-h" @click="jumpTo('swiper')"><text>swiper可滑动视图</text></view>
	</view>
	
	
	<view class="s-container" >
		<view class="s-panel-title" >2. 基础内容</view>
		<view class="s-panel-h" @click="jumpTo('text')"><text>text文本编辑</text></view>
		<view class="s-panel-h" @click="jumpTo('rich-text')"><text>rich-text富文本编辑</text></view>
		<view class="s-panel-h" @click="jumpTo('progress')"><text>progress进度条</text></view>
	</view>
	
	<!-- 3. 表单组件 -->
			<view class="s-container" >
				<view class="s-panel-title">3. 表单组件</view>
			<view class="s-panel-h"@click="jumpTo('button')">
				<text>1. button</text>
			</view>
			<view class="s-panel-h" @click="jumpTo('radio')">
				<text>2. radio</text>
			</view>
			<view class="s-panel-h" @click="jumpTo('checkbox')">
				<text>3. checkbox</text>
			</view>
			<view class="s-panel-h" @click="jumpTo('input')">
				<text>4. input</text>
			</view>
			<view class="s-panel-h" @click="jumpTo('picker')">
				<text>5. picker</text>
			</view>
			<view class="s-panel-h" @click="jumpTo('slider')">
            <text>6. slider</text>
        </view>
			<view class="s-panel-h" @click="jumpTo('switch')">
				<text>7. switch</text>
			</view>
			<view class="s-panel-h" @click="jumpTo('textarea')">
				<text>8. textarea</text>
			</view>
			<view class="s-panel-h" @click="jumpTo('form')">
				<text>9. form</text>
			</view>
		</view>
		
	<!-- 4. 其他组件 -->
			<view class="s-container" >
				<view class="s-panel-title">4. 其他组件</view>
			<!-- 【添加这里】 -->
					<view class="s-panel-h" @click="jumpTo('navigator')">
						<text>1. navigator</text>
					</view>
					<view class="s-panel-h" @click="jumpTo('image')">
						<text>2. image</text>
					</view>
					<view class="s-panel-h" @click="jumpTo('video')">
						<text>3. video</text>
					</view>
					<view class="s-panel-h" @click="jumpTo('map')">
						<text>4. map</text>
					</view>
			</view>
</template>

<script>
	export default {
		data() {
			return {
				
			}
		},
		methods: {
			jumpTo(e){
				uni.navigateTo({
					url:"/pages/component/"+ e +"/"+ e
				})
			}
		}
	}
</script>

<style>
@import url("../../../static/css/css.css");
</style>
