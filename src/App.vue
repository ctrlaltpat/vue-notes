<template>
  <div class="notes">
    <TopBar />
    <DragCol
      height="calc(100% - 32px)"
      width="100%"
      :leftPercent="25"
      :slider-width="2"
      slider-bg-color="black"
    >
      <template #left>
        <List :notes="notes" />
      </template>
      <template #right>
        <!-- <Tiptap v-model="content" /> -->
        <VueQuill :placeholder="'Vue note...'" v-model.trim="content" />
        <!-- <code>{{ content }}</code> -->
      </template>
    </DragCol>
  </div>
</template>

<script>
import TopBar from "./components/TopBar.vue";
import List from "./components/List.vue";
// import Tiptap from "./components/Tiptap.vue";
import VueQuill from "./components/VueQuill.vue";
import { DragCol } from "vue-resizer";

export default {
  name: "App",
  components: {
    TopBar,
    List,
    // Tiptap,
    DragCol,
    VueQuill,
  },
  data() {
    return {
      content: "",
      currentNote: {},
      notes: [],
    };
  },
  created() {
    this.notes = [
      {
        _id: "32jrn2fqo453iwrgf",
        title: "this is the title",
        content:
          "some content, some more content, even more content, yet anoteh rbit of content, and finally some content",
        lastUpdated: "2025-03-27T13:10:32.918Z",
      },
      {
        _id: "32jedwefv43943ff",
        title: "this is the title",
        content:
          "some content, some more content, even more content, yet anoteh rbit of content, and finally some content",
        lastUpdated: "2025-03-27T13:15:05.028Z",
      },
    ];
  },
};
</script>

<style scoped>
.notes {
  height: 80vh;
  border: 1px solid grey;
  border-radius: 10px;
}
</style>
