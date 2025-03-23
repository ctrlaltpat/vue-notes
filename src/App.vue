<template>
  <div class="notes">
    <div class="top">
      <div>
        <span>&#10005;</span>
        <span>—</span>
        <span> &#10094;&#10095; </span>
      </div>
      <!-- TODO -->
      <h5>title</h5>
    </div>
    <DragCol
      height="100%"
      width="100%"
      :leftPercent="25"
      :slider-width="2"
      slider-bg-color="black"
    >
      <template #left> </template>
      <template #right>
        <Tiptap v-model="content" />
        <!-- <code>{{ content }}</code> -->
      </template>
    </DragCol>
  </div>
</template>

<script>
import Tiptap from "./components/Tiptap.vue";
import { DragCol } from "vue-resizer";

export default {
  name: "App",
  components: {
    Tiptap,
    DragCol,
  },
  data() {
    return {
      content: "vue notes",
      notes: [],
    };
  },
};
</script>

<style scoped>
.notes {
  height: 80vh;
  border: 1px solid grey;
  border-radius: 10px;

  .top {
    display: flex;
    align-items: center;
    height: 24px;
    background-color: rgb(50, 50, 50);
    border-radius: 10px 10px 0 0;
    padding: 4px;
    div {
      display: flex;
      margin-right: 20px;
      cursor: pointer;

      span {
        display: inline-block;
        border-radius: 100%;
        height: 14px;
        width: 14px;
        margin: 4px;
        color: transparent;
        font-size: 0.5rem;
        font-weight: bold;
        line-height: 1rem;
      }
      span:nth-child(1) {
        background-color: #dc1a1a;
      }
      span:nth-child(2) {
        background-color: rgb(248, 197, 63);
      }
      span:nth-child(3) {
        background-color: rgb(14, 218, 14);
      }
      &:hover {
        span:nth-child(3) {
          color: rgb(82, 82, 82);
        }
      }
    }
    h5 {
      font-weight: 400;
    }
  }
}
</style>
