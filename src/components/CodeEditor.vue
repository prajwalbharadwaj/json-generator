<script setup>
import { javascript } from '@codemirror/lang-javascript';
import { EditorState } from '@codemirror/state';
import { basicSetup, EditorView } from 'codemirror';
import { onBeforeUnmount, onMounted, ref } from 'vue';

const props = defineProps({
  modelValue: { type: String, required: true },
  insertTextAtCursor: { type: String },
});
const emit = defineEmits(['update:modelValue']);

const editorContainer = ref(null);
let view = null;

// function insertAtCursor(text) {
//   if (!editorContainer.value)
//     return;

//   const doc = editorContainer.value.getDoc();
//   const cursor = doc.getCursor();
//   doc.replaceRange(text, cursor);

//   // Move cursor to end of inserted text
//   const lines = text.split('\n');
//   const lastLine = cursor.line + lines.length - 1;
//   const lastCh = lines.length === 1
//     ? cursor.ch + text.length
//     : lines[lines.length - 1].length;
//   doc.setCursor({ line: lastLine, ch: lastCh });

//   editorContainer.value.focus();
// }

function insertAtCursor(text) {
  if (!view)
    return;

  const transaction = view.state.update({
    changes: {
      from: view.state.selection.main.head, // insert at cursor
      insert: text,
    },
  });

  view.dispatch(transaction);
}

onMounted(() => {
  const sampleJson = JSON.stringify(
    { name: 'Prajwal', role: 'Frontend Engineer', stack: ['Vue', 'React'] },
    null,
    2,
  );

  const state = EditorState.create({
    doc: props.modelValue,
    extensions: [
      basicSetup,
      javascript(),
      EditorView.updateListener.of((update) => {
        if (update.docChanged) {
          emit('update:modelValue', update.state.doc.toString());
        }
      }),
    ],
  });

  // ✅ Using `new` keyword
  view = new EditorView({
    state,
    parent: editorContainer.value,
  });
});

onBeforeUnmount(() => {
  if (view)
    view.destroy();
});

watch(() => props.insertTextAtCursor, (newValue) => {
  insertAtCursor(newValue);
});
</script>

<template>
  <div ref="editorContainer" />
</template>

<style scoped>
.cm-editor {
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 14px;
  min-height: 250px;
}
</style>
