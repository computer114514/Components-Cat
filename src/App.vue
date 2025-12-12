<script lang="js" setup>
    // import {fetchCat} from "./components/fetchCat.vue"
    //经典错误
    //{}是export多个，因此要{}包裹，fetchCat整个组件是默认导出
    import fetchCat from "./components/fetchDataAndCat/fetchCat.vue"
    import fetchcatFetch from "./components/fetchDataAndCat/fetchcatFetch.vue"
    
    import CatImgStore from "./components/dataSelectAndCatImg/CatImgStore.vue";
    //喂喂喂，github先生，能看到这行字吗，能的话你就很棒咯
</script>

<template>
    <!-- <fetchCat></fetchCat> -->
    <CatImgStore></CatImgStore>
</template>

<style scoped>
</style>
