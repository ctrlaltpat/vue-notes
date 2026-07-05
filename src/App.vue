<template>
  <div class="notes" :class="{ 'notes--mobile': isMobile }">
    <TopBar
      :title="currentNoteTitle"
      :theme="dataTheme"
      :has-note="!!currentNoteId"
      @save="saveNotes"
      @toggle-theme="toggleTheme"
      @export-note="exportNote"
    />

    <!-- Desktop: resizable split pane -->
    <template v-if="!isMobile">
      <DragCol
        height="calc(100% - 36px)"
        width="100%"
        :leftPercent="25"
        :slider-width="2"
        :slider-bg-color="dataTheme === 'dark' ? '#525252' : '#d0d0d0'"
      >
        <template #left>
          <List
            :notes="notes"
            :currentNoteId="currentNoteId"
            @select-note="selectNote"
            @new-note="createNote"
            @delete-note="deleteNote"
          />
        </template>
        <template #right>
          <div class="editor-area">
            <VueQuill
              v-if="currentNoteId"
              :key="currentNoteId"
              :placeholder="'Write something...'"
              v-model.trim="editingContent"
            />
            <div v-else class="no-note-selected">
              <p>Select a note or create a new one</p>
              <button @click="createNote">&#43; New Note</button>
            </div>
          </div>
        </template>
      </DragCol>
    </template>

    <!-- Mobile: stacked layout with toggle -->
    <template v-else>
      <div class="mobile-layout" v-if="mobileView === 'list'">
        <List
          :notes="notes"
          :currentNoteId="currentNoteId"
          @select-note="openNoteMobile"
          @new-note="createNoteMobile"
          @delete-note="deleteNote"
        />
      </div>
      <div class="mobile-layout editor-area" v-else>
        <div class="mobile-editor-header">
          <button class="btn-back" @click="mobileView = 'list'">&#8592; Notes</button>
        </div>
        <VueQuill
          v-if="currentNoteId"
          :key="currentNoteId"
          :placeholder="'Write something...'"
          v-model.trim="editingContent"
        />
        <div v-else class="no-note-selected">
          <p>Select a note or create a new one</p>
          <button @click="createNote">&#43; New Note</button>
        </div>
      </div>
    </template>
  </div>
</template>

<script>
import TopBar from "./components/TopBar.vue";
import List from "./components/List.vue";
import VueQuill from "./components/VueQuill.vue";
import { DragCol } from "vue-resizer";
import TurndownService from "turndown";

const STORAGE_KEY = "vue-notes-data";
const THEME_KEY = "vue-notes-theme";

const turndown = new TurndownService({
  headingStyle: "atx",
  bulletListMarker: "-",
  codeBlockStyle: "fenced",
});

function makeId() {
  return Date.now().toString(36) + Math.random().toString(36).slice(2, 9);
}

function loadNotes() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    return raw ? JSON.parse(raw) : [];
  } catch {
    return [];
  }
}

function loadTheme() {
  try {
    const saved = localStorage.getItem(THEME_KEY);
    if (saved === "light" || saved === "dark") return saved;
  } catch { /* ignore */ }
  return window.matchMedia("(prefers-color-scheme: light)").matches ? "light" : "dark";
}

export default {
  name: "App",
  components: { TopBar, List, DragCol, VueQuill },
  data() {
    return {
      content: "",
      currentNoteId: "",
      editingContent: "",
      notes: [],
      dataTheme: "dark",
      windowWidth: window.innerWidth,
      mobileView: "list",
      _loadingNote: false,
    };
  },
  computed: {
    isMobile() {
      return this.windowWidth < 768;
    },
    currentNoteTitle() {
      if (!this.currentNoteId) return "Vue Notes";
      const note = this.notes.find((n) => n._id === this.currentNoteId);
      return note ? note.title || "Untitled" : "Vue Notes";
    },
  },
  watch: {
    editingContent: {
      handler(newVal) {
        // skip while programmatically loading a note to avoid overwrites
        if (this._loadingNote) return;
        // auto-update the current note as user types
        if (!this.currentNoteId) return;
        const note = this.notes.find((n) => n._id === this.currentNoteId);
        if (!note) return;
        note.content = newVal;
        // update title from first line / plain-text snippet
        const plain = newVal.replace(/<[^>]*>/g, "").trim();
        note.title = plain.slice(0, 60) || "Untitled";
        note.lastUpdated = new Date().toISOString();
      },
    },
  },
  created() {
    this.notes = loadNotes();
    this.dataTheme = loadTheme();
    this.applyTheme();
  },
  mounted() {
    window.addEventListener("resize", this.onResize);
    // if notes exist, select the first one
    if (this.notes.length > 0) {
      this.selectNote(this.notes[0]._id);
    }
  },
  beforeUnmount() {
    window.removeEventListener("resize", this.onResize);
  },
  methods: {
    onResize() {
      this.windowWidth = window.innerWidth;
    },

    /* ── Theme ── */
    toggleTheme() {
      this.dataTheme = this.dataTheme === "dark" ? "light" : "dark";
      this.applyTheme();
      localStorage.setItem(THEME_KEY, this.dataTheme);
    },
    applyTheme() {
      document.documentElement.setAttribute("data-theme", this.dataTheme);
    },

    /* ── Notes CRUD ── */
    selectNote(id) {
      this._loadingNote = true;
      this.currentNoteId = id;
      const note = this.notes.find((n) => n._id === id);
      if (note) {
        this.editingContent = note.content;
      }
      this.$nextTick(() => {
        this._loadingNote = false;
      });
    },
    createNote() {
      const note = {
        _id: makeId(),
        title: "Untitled",
        content: "",
        lastUpdated: new Date().toISOString(),
      };
      this.notes.unshift(note);
      this.currentNoteId = note._id;
      this.editingContent = "";
    },
    openNoteMobile(id) {
      this.selectNote(id);
      this.mobileView = "editor";
    },
    createNoteMobile() {
      this.createNote();
      this.mobileView = "editor";
    },
    deleteNote(id) {
      this.notes = this.notes.filter((n) => n._id !== id);
      if (this.currentNoteId === id) {
        this.currentNoteId = this.notes.length > 0 ? this.notes[0]._id : "";
        this.editingContent = this.currentNoteId
          ? this.notes.find((n) => n._id === this.currentNoteId)?.content || ""
          : "";
      }
      this.saveNotes();
    },
    exportNote() {
      if (!this.currentNoteId) return;
      const note = this.notes.find((n) => n._id === this.currentNoteId);
      if (!note || !note.content) return;

      const md = turndown.turndown(note.content);
      const filename = (note.title || "untitled").replace(/[^a-z0-9]/gi, "_").toLowerCase() + ".md";
      const blob = new Blob([md], { type: "text/markdown;charset=utf-8" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = filename;
      a.click();
      URL.revokeObjectURL(url);
    },
    saveNotes() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(this.notes));
      } catch (e) {
        console.error("Failed to save notes:", e);
      }
    },
  },
};
</script>

<style scoped>
.notes {
  height: 80vh;
  width: 100%;
  border: 1px solid var(--border-color);
  border-radius: 10px;
  display: flex;
  flex-direction: column;
  background-color: var(--bg-primary);
  transition: border-color 0.3s;
}

.editor-area {
  height: 100%;
  overflow-y: auto;
}

.no-note-selected {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100%;
  color: var(--text-muted);
  gap: 12px;
}

/* ── Mobile ── */
.mobile-layout {
  flex: 1;
  overflow-y: auto;
  border-radius: 0 0 6px 6px;
}

.mobile-editor-header {
  padding: 6px 10px;
  border-bottom: 1px solid var(--border-color);
  background-color: var(--bg-secondary);
}

.btn-back {
  font-size: 0.85rem;
  padding: 4px 12px;
}

@media (max-width: 767px) {
  .notes {
    height: calc(100vh - 1rem);
    max-height: 100vh;
    border-radius: 6px;
  }

  .notes--mobile {
    height: calc(100vh - 16px);
  }
}
</style>