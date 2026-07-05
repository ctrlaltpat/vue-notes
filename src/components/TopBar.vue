<template>
  <div class="top">
    <div class="traffic-lights">
      <span class="close" title="Close">&#10005;</span>
      <span class="minimize" title="Minimize">—</span>
      <span class="maximize" title="Maximize">&#10094;&#10095;</span>
    </div>
    <h5>{{ title }}</h5>
    <div class="actions">
      <button class="btn-save" @click="$emit('save')" title="Save notes">
        &#128190; Save
      </button>
      <button class="btn-export" @click="$emit('export-note')" title="Export note as Markdown" :disabled="!hasNote">
        &#128196; .md
      </button>
      <button class="btn-theme" @click="$emit('toggle-theme')" :title="theme === 'dark' ? 'Switch to light mode' : 'Switch to dark mode'">
        {{ theme === 'dark' ? '☀' : '☾' }}
      </button>
    </div>
  </div>
</template>

<script lang="ts">
export default {
  props: {
    title: {
      type: String,
      default: "New Note",
    },
    theme: {
      type: String,
      default: "dark",
    },
    hasNote: {
      type: Boolean,
      default: false,
    },
  },
  emits: ["save", "toggle-theme", "export-note"],
};
</script>

<style lang="scss" scoped>
.top {
  display: flex;
  align-items: center;
  height: 36px;
  background-color: var(--bg-tertiary);
  border-radius: 10px 10px 0 0;
  padding: 4px 12px;
  gap: 12px;

  .traffic-lights {
    display: flex;
    flex-shrink: 0;
    cursor: pointer;

    span {
      display: inline-block;
      border-radius: 100%;
      height: 13px;
      width: 13px;
      margin: 3px;
      color: transparent;
      font-size: 0.5rem;
      font-weight: bold;
      line-height: 0.8rem;
    }
    .close    { background-color: #dc1a1a; }
    .minimize { background-color: rgb(248, 197, 63); }
    .maximize { background-color: rgb(14, 218, 14); }

    &:hover span {
      color: rgb(82, 82, 82);
    }
  }

  h5 {
    flex: 1;
    font-weight: 400;
    margin: 0;
    text-align: center;
    color: var(--text-primary);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .actions {
    display: flex;
    gap: 6px;
    flex-shrink: 0;
  }

  .btn-save {
    font-size: 0.75rem;
    padding: 3px 10px;
  }

  .btn-export {
    font-size: 0.75rem;
    padding: 3px 10px;
  }

  .btn-export:disabled {
    opacity: 0.4;
    cursor: not-allowed;
  }

  .btn-theme {
    font-size: 1rem;
    padding: 2px 8px;
    line-height: 1;
    background: transparent;
    border: 1px solid var(--border-color);
    border-radius: 6px;
    color: var(--text-primary);
    cursor: pointer;
    transition: background-color 0.2s;

    &:hover {
      background-color: var(--bg-hover);
    }
  }
}

/* ── Mobile ── */
@media (max-width: 767px) {
  .top {
    height: 40px;
    border-radius: 6px 6px 0 0;
    padding: 4px 8px;
    gap: 6px;

    h5 {
      font-size: 0.8rem;
    }

    .traffic-lights span {
      height: 10px;
      width: 10px;
      margin: 2px;
    }

    .btn-save {
      font-size: 0.7rem;
      padding: 2px 8px;
    }

    .btn-export {
      font-size: 0.7rem;
      padding: 2px 8px;
    }

    .btn-theme {
      font-size: 0.85rem;
      padding: 1px 6px;
    }
  }
}
</style>