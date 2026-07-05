<template>
  <QuillEditor
    theme="snow"
    toolbar="full"
    ref="editor"
    contentType="html"
    :placeholder="placeholder"
    v-model:content="content"
    @textChange="updateContent"
  />
</template>

<script lang="ts">
import { QuillEditor } from "@vueup/vue-quill";
import "@vueup/vue-quill/dist/vue-quill.snow.css";

export default {
  components: {
    QuillEditor,
  },
  data() {
    return {
      content: this.modelValue,
    };
  },
  props: {
    modelValue: {
      type: String,
      default: "",
    },
    placeholder: {
      type: String,
      default: "",
    },
  },
  watch: {
    modelValue: {
      immediate: true,
      handler(value) {
        if (this.content === value) return;
        this.content = value;
        if (!value) {
          this.$nextTick(() => {
            this.$refs.editor?.setHTML("");
          });
        }
      },
    },
  },
  methods: {
    updateContent() {
      this.$emit("update:modelValue", this.content);
    },
  },
};
</script>

<style lang="scss">
/* theme-aware overrides for Quill */
[data-theme="light"] {
  .ql-toolbar.ql-snow {
    border-color: #d0d0d0;
    background-color: #f5f5f5;
  }
  .ql-snow .ql-stroke {
    stroke: #444;
  }
  .ql-snow .ql-fill {
    fill: #444;
  }
  .ql-snow.ql-toolbar button:hover,
  .ql-snow .ql-toolbar button:hover,
  .ql-snow.ql-toolbar button.ql-active,
  .ql-snow .ql-toolbar button.ql-active,
  .ql-snow.ql-toolbar .ql-picker-label:hover,
  .ql-snow .ql-toolbar .ql-picker-label.ql-active,
  .ql-snow.ql-toolbar .ql-picker-item:hover,
  .ql-snow .ql-toolbar .ql-picker-item.ql-selected {
    color: #213547;
  }
  .ql-snow.ql-toolbar button.ql-active .ql-stroke,
  .ql-snow .ql-toolbar button.ql-active .ql-stroke,
  .ql-snow.ql-toolbar button.ql-active .ql-fill,
  .ql-snow .ql-toolbar button.ql-active .ql-fill {
    stroke: #213547;
  }
  .ql-snow.ql-toolbar button.ql-active .ql-fill,
  .ql-snow .ql-toolbar button.ql-active .ql-fill {
    fill: #213547;
  }
  .ql-editor.ql-blank::before {
    color: #999;
  }
}

[data-theme="dark"] {
  .ql-toolbar.ql-snow {
    border-color: #525252;
    background-color: #2a2a2a;
  }
  .ql-snow .ql-stroke {
    stroke: #ccc;
  }
  .ql-snow .ql-fill {
    fill: #ccc;
  }
  .ql-snow .ql-picker {
    color: #ccc;
  }
  .ql-snow .ql-picker-options {
    background-color: #2a2a2a;
    color: #ccc;
    border-color: #525252;
  }
  .ql-snow.ql-toolbar button:hover,
  .ql-snow .ql-toolbar button:hover,
  .ql-snow.ql-toolbar button.ql-active,
  .ql-snow .ql-toolbar button.ql-active,
  .ql-snow.ql-toolbar .ql-picker-label:hover,
  .ql-snow .ql-toolbar .ql-picker-label.ql-active,
  .ql-snow.ql-toolbar .ql-picker-item:hover,
  .ql-snow .ql-toolbar .ql-picker-item.ql-selected {
    color: #fbfedb;
  }
  .ql-snow.ql-toolbar button.ql-active .ql-stroke,
  .ql-snow .ql-toolbar button.ql-active .ql-stroke,
  .ql-snow.ql-toolbar button.ql-active .ql-fill,
  .ql-snow .ql-toolbar button.ql-active .ql-fill {
    stroke: #fbfedb;
  }
  .ql-snow.ql-toolbar button.ql-active .ql-fill,
  .ql-snow .ql-toolbar button.ql-active .ql-fill {
    fill: #fbfedb;
  }
  .ql-container.ql-snow {
    border-color: #525252;
    color: rgba(255, 255, 255, 0.87);
  }
  .ql-editor.ql-blank::before {
    color: #737373;
  }
}

.ql-toolbar.ql-snow {
  border-top: 0;
  border-left: 0;
  border-right: 0;
}
.ql-container.ql-snow {
  border: 0px;
}

/* ── Mobile: smaller quill toolbar ── */
@media (max-width: 767px) {
  .ql-toolbar.ql-snow {
    padding: 4px 6px;
  }
  .ql-toolbar.ql-snow .ql-formats {
    margin-right: 6px;
  }
  .ql-snow.ql-toolbar button {
    width: 26px;
    height: 26px;
  }
  .ql-snow .ql-picker {
    height: 26px;
  }
}
</style>