<template>
  <div class="note-list">
    <div class="list-header">
      <span class="list-title">Notes</span>
      <button class="btn-new-note" @click="$emit('new-note')" title="New note">&#43;</button>
    </div>
    <div class="list-items">
      <div
        v-for="note in sortedNotes"
        :key="note._id"
        class="note-list-item"
        :class="{ active: currentNoteId === note._id }"
        @click="$emit('select-note', note._id)"
      >
        <div class="note-info">
          <div class="note-title">{{ note.title || "Untitled" }}</div>
          <div class="note-excerpt">{{ note.content?.replace(/<[^>]*>/g, '').slice(0, 40) || "Empty note" }}</div>
        </div>
        <button
          class="btn-delete"
          @click.stop="$emit('delete-note', note._id)"
          title="Delete note"
        >&times;</button>
      </div>
      <div v-if="sortedNotes.length === 0" class="empty-state">
        No notes yet. Click <strong>&#43;</strong> to create one.
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import { Note } from "../types";

export default {
  name: "List",
  props: {
    notes: { type: Array, default: () => <Note[]>[] },
    currentNoteId: { type: String, default: "" },
  },
  emits: ["select-note", "new-note", "delete-note"],
  computed: {
    sortedNotes() {
      return [...this.notes].sort(
        (a, b) => new Date(b.lastUpdated).getTime() - new Date(a.lastUpdated).getTime()
      );
    },
  },
};
</script>

<style lang="scss" scoped>
.note-list {
  display: flex;
  flex-direction: column;
  height: 100%;
  background-color: var(--bg-secondary);
  border-radius: 0 0 0 6px;
}

.list-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 8px 10px;
  border-bottom: 1px solid var(--border-color);
  flex-shrink: 0;

  .list-title {
    font-weight: 600;
    font-size: 0.8rem;
    text-transform: uppercase;
    letter-spacing: 0.04em;
    color: var(--text-secondary);
  }

  .btn-new-note {
    font-size: 1.2rem;
    padding: 2px 10px;
    line-height: 1;
    border-radius: 4px;
  }
}

.list-items {
  flex: 1;
  overflow-y: auto;
}

.note-list-item {
  display: flex;
  align-items: center;
  padding: 10px 10px;
  border-bottom: 1px solid var(--border-color);
  text-align: left;
  cursor: pointer;
  transition: background-color 0.15s;

  &:hover {
    background-color: var(--bg-hover);
  }

  &.active {
    background-color: var(--note-active);
  }

  .note-info {
    flex: 1;
    min-width: 0;
  }

  .note-title {
    font-weight: 500;
    font-size: 0.85rem;
    color: var(--text-primary);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .note-excerpt {
    font-size: 0.7rem;
    color: var(--text-muted);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    margin-top: 2px;
  }

  .btn-delete {
    flex-shrink: 0;
    background: transparent;
    border: none;
    color: var(--text-muted);
    font-size: 1.1rem;
    padding: 2px 6px;
    border-radius: 4px;
    opacity: 0;
    transition: opacity 0.15s, color 0.15s;

    &:hover {
      color: var(--danger);
      background-color: transparent;
    }
  }

  &:hover .btn-delete {
    opacity: 1;
  }
}

.empty-state {
  padding: 24px 12px;
  color: var(--text-muted);
  font-size: 0.85rem;
  text-align: center;
}

/* ── Mobile ── */
@media (max-width: 767px) {
  .list-header {
    padding: 6px 10px;

    .list-title {
      font-size: 0.75rem;
    }
  }

  .note-list-item {
    padding: 10px 8px;

    .note-title {
      font-size: 0.8rem;
    }

    .btn-delete {
      opacity: 1;
      font-size: 1rem;
      padding: 2px 5px;
    }
  }
}
</style>