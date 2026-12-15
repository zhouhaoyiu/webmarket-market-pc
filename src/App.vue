<template>
  <div id="app">
    <router-view />
    <Footer v-if="$route.fullPath === '/home'"></Footer>
  </div>
</template>

<script lang="ts">
import { Component, Vue, toNative } from "vue-facing-decorator";
import Footer from "./components/footer.vue";
import getGoods from "./utils/getGoods";
import getGoodsClassification from "./utils/getGoodsClassifacation";
@Component({
  components: { Footer },
})
class App extends Vue {
  public mounted(): void {
    Promise.all([getGoodsClassification(), getGoods()]).catch((error) => {
      console.error("商品数据加载失败", error);
      this.$message.error("暂时无法连接商城服务，请稍后重试。");
    });
  }
}
export default toNative(App);
</script>

<style lang="scss" scoped>
#app {
  font-family: apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
    "Helvetica Neue", Arial, sans-serif;
  height: 100vh;
  overflow: auto;
  width: 100vw;
  display: flex;
  flex-direction: column;
  background: $pri; 
}
</style>
