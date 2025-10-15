<script setup>
import { json } from '@codemirror/lang-json';
import { EditorState } from '@codemirror/state';
import { basicSetup, EditorView } from 'codemirror';
import { onBeforeUnmount, onMounted, ref, watch } from 'vue';

const props = defineProps({
  content: { type: String, default: '' },
});

let view = null;
const outputContainer = ref(null);

onMounted(() => {
  const state = EditorState.create({
    doc: props.content,
    extensions: [
      basicSetup,
      json(),
      // EditorView.editable.of(false), // read-only
    ],
  });

  // ✅ Using `new` keyword
  view = new EditorView({
    state,
    parent: outputContainer.value,
  });
});

// Update output when prop changes
watch(() => props.content, (newVal) => {
  if (view) {
    const state = EditorState.create({
      doc: newVal,
      extensions: view.state.facet(EditorState.extension),
    });
    view.setState(state);
  }
});

onBeforeUnmount(() => {
  if (view)
    view.destroy();
});
</script>

<template>
  <div ref="outputContainer" />
</template>

<style scoped>
.cm-editor {
  border: 1px solid #eee;
  border-radius: 6px;
  font-size: 14px;
  min-height: 200px;
  background-color: #fafafa;
}
</style>
