<!-- pages/components/slider/slider.vue -->
<template>
    <view class="wrapper">
        <view class="title">1. 基础用法</view>
        <view class="box">
            <slider v-model="value1" show-value />
        </view>
        <view class="result-small">当前值: {{value1}}</view>
        
        <view class="title">2. 设置步长 (step=10)</view>
        <view class="box">
            <slider v-model="value2" min="0" max="100" step="10" show-value />
        </view>
        <view class="result-small">当前值: {{value2}}</view>
    </view>
</template>

<script setup>
// 导入 ref
import { ref } from 'vue';

// 1. 定义v-model绑定的变量
const value1 = ref(50); // 默认值 50
const value2 = ref(20); // 默认值 20
</script>

<style>
/* 通用样式，可以复用 */
.wrapper {
    padding: 15px;
}
.title {
    font-size: 16px;
    font-weight: bold;
    padding: 10px 0;
    margin-top: 10px;
}
.box {
    padding: 15px;
    background-color: #fff;
    border-radius: 5px;
}
.result-small {
    margin-top: 10px;
    padding: 5px;
    font-size: 14px;
    color: #666;
}
/* slider 样式微调 */
slider {
    margin: 10px 0;
}
</style>