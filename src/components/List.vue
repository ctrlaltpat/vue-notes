<template>
  <div class="note-list">
    <div class="note-list-item" v-for="note in sortedNotes">
      <div class="note-title">
        {{ note.title }}
      </div>
      <div class="note-excerpt">{{ note.content.slice(0, 20) }}...</div>
    </div>
  </div>
</template>

<script lang="ts">
import { Note } from "../types";

export default {
  name: "List",
  props: {
    notes: { type: Array, default: () => <Note[]>[] },
  },
  methods: {
    selectNote() {
      console.log("select note");
    },
    changeNote() {
      console.log("change note");
    },
  },
  computed: {
    sortedNotes() {
      return this.notes.sort((a, b) => a.lastUpdated - b.lastUpdated);
    },
  },
};
</script>

<style lang="scss" scoped>
.note-list {
  display: flex;
  flex-direction: column;
  .note-list-item {
    display: inline-block;
    padding: 8px;
    border-bottom: 1px solid #737373;
    text-align: left;
    cursor: pointer;
  }
}
</style>
