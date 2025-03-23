<template>
  <div class="note-editor">
    <div v-if="editor" class="menu">
      <button
        :disabled="!editor.can().chain().focus().toggleBold().run()"
        :class="{ active: editor.isActive('bold') }"
        @click="editor.chain().focus().toggleBold().run()"
      >
        <MdFormatBold />
      </button>
      <button
        :disabled="!editor.can().chain().focus().toggleItalic().run()"
        :class="{ active: editor.isActive('italic') }"
        @click="editor.chain().focus().toggleItalic().run()"
      >
        <MdFormatItalic />
      </button>
      <button
        :disabled="!editor.can().chain().focus().toggleStrike().run()"
        :class="{ active: editor.isActive('strike') }"
        @click="editor.chain().focus().toggleStrike().run()"
      >
        <MdFormatStrikethrough />
      </button>
      <button
        :class="{ active: editor.isActive('paragraph') }"
        @click="editor.chain().focus().setParagraph().run()"
        v-text="'p'"
      />
      <button
        :class="{
          active: editor.isActive('heading', { level: 1 }),
        }"
        @click="editor.chain().focus().toggleHeading({ level: 1 }).run()"
        v-text="'h1'"
      />
      <button
        :class="{
          active: editor.isActive('heading', { level: 2 }),
        }"
        @click="editor.chain().focus().toggleHeading({ level: 2 }).run()"
        v-text="'h2'"
      />
      <button
        :class="{
          active: editor.isActive('heading', { level: 3 }),
        }"
        @click="editor.chain().focus().toggleHeading({ level: 3 }).run()"
        v-text="'h3'"
      />
      <button
        :class="{ active: editor.isActive('bulletList') }"
        @click="editor.chain().focus().toggleBulletList().run()"
      >
        <MdFormatListBulleted />
      </button>
      <button
        :class="{ active: editor.isActive('orderedList') }"
        @click="editor.chain().focus().toggleOrderedList().run()"
      >
        <MdFormatListNumbered />
      </button>
      <button
        :class="{ active: editor.isActive({ textAlign: 'left' }) }"
        @click="editor.chain().focus().setTextAlign('left').run()"
      >
        <MdFormatAlignLeft />
      </button>
      <button
        :class="{ active: editor.isActive({ textAlign: 'center' }) }"
        @click="editor.chain().focus().setTextAlign('center').run()"
      >
        <MdFormatAlignCenter />
      </button>
      <button
        :class="{ active: editor.isActive({ textAlign: 'right' }) }"
        @click="editor.chain().focus().setTextAlign('right').run()"
      >
        <MdFormatAlignRight />
      </button>
      <button
        :class="{ active: editor.isActive('blockquote') }"
        @click="editor.chain().focus().toggleBlockquote().run()"
      >
        <MdFormatQuote />
      </button>
      <button
        @click="editor.chain().focus().setHorizontalRule().run()"
        v-text="'----'"
      />
      <button
        @click="editor.chain().focus().setHardBreak().run()"
        v-text="'<br>'"
      />
      <br />
      <button
        :disabled="!editor.can().chain().focus().undo().run()"
        @click="editor.chain().focus().undo().run()"
      >
        <MdUndo />
      </button>
      <button
        :disabled="!editor.can().chain().focus().redo().run()"
        @click="editor.chain().focus().redo().run()"
      >
        <MdRedo />
      </button>
    </div>
    <editor-content :editor="editor" />
  </div>
</template>

<script setup lang="ts">
import { ShallowRef, watch } from "vue";
import { useEditor, EditorContent, Editor } from "@tiptap/vue-3";
import StarterKit from "@tiptap/starter-kit";
import TextAlign from "@tiptap/extension-text-align";
import {
  MdFormatBold,
  MdFormatItalic,
  MdFormatStrikethrough,
  MdFormatListBulleted,
  MdFormatListNumbered,
  MdFormatQuote,
  MdUndo,
  MdRedo,
  MdFormatAlignLeft,
  MdFormatAlignRight,
  MdFormatAlignCenter,
} from "@kalimahapps/vue-icons";

const props = withDefaults(
  defineProps<{
    modelValue?: string | null;
  }>(),
  {
    modelValue: "",
  }
);

const emit = defineEmits<{
  (event: "update:modelValue", value: string | null): void;
}>();

const editor = useEditor({
  content: props.modelValue,
  extensions: [
    StarterKit,
    TextAlign.configure({
      types: ["heading", "paragraph"],
      alignments: ["left", "center", "right"],
    }),
  ],
  onUpdate: () => {
    emit("update:modelValue", editor.value?.getHTML());
  },
}) as ShallowRef<Editor>;

watch(
  () => props.modelValue,
  (value) => {
    const isSame = editor.value.getHTML() === value;

    if (isSame) {
      return;
    }

    editor.value.commands.setContent(value, false);
  }
);
</script>

<style scoped>
.note-editor {
  padding: 10px;
  .menu {
    padding: 0 0 10px;
    button {
      height: 30px;
      padding: 0 4px;
      margin: 2px;
      border-radius: 4px;
      border: 1px solid #efefef;
      font-size: 1rem;

      &.hover {
        cursor: pointer;
      }

      &.active {
        border-color: rgb(248, 197, 63);
        font-weight: bold;
      }
    }
  }
}
</style>
