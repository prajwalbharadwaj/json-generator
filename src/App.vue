<script setup>
import CodeEditor from '~/components/CodeEditor.vue';
import Navbar from '~/components/Navbar.vue';
import OutputEditor from '~/components/OutputEditor.vue';

const defaultTemplate = {
  users: [
    '{{repeat(4)}}',
    { id: 1, name: 'Alice' },
    { id: 2, name: 'Bob' },
  ],
};
// const defaultTemplate = `{
//   "users": [
//   'repeat(4)',
//     { "id": 1, "name": "Alice" },
//     { "id": 2, "name": "Bob" }
//   ]
// }`;

const template = ref(JSON.stringify(defaultTemplate, null, 2));
const output = ref('');
const tabSize = ref(2);
const insertTextAtCursor = ref(false);

function processRepeat(data) {
  // Handle arrays
  if (Array.isArray(data)) {
    const result = [];

    for (let i = 0; i < data.length; i++) {
      const item = data[i];

      // Check if item is a repeat directive
      if (typeof item === 'string' && item.startsWith('{{repeat(') && item.endsWith(')}}')) {
        const count = Number.parseInt(item.match(/\d+/)[0]);
        const nextItem = data[i + 1];

        if (nextItem !== undefined) {
          // Duplicate the next item 'count' times
          for (let j = 0; j < count; j++) {
            result.push(processRepeat(nextItem));
          }
          // Skip the next item since we've already processed it
          i++;
        }
      }
      else {
        // Recursively process the item
        result.push(processRepeat(item));
      }
    }

    return result;
  }

  // Handle objects
  if (typeof data === 'object' && data !== null) {
    const result = {};

    for (const key in data) {
      result[key] = processRepeat(data[key]);
    }

    return result;
  }

  // Return primitive values as-is
  return data;
}

function generateJson() {
  output.value = '';

  const s = processRepeat(JSON.parse(template.value));
  setTimeout(() => {
    try {
      const parsed = s;
      output.value = JSON.stringify(parsed, null, tabSize.value);
    }
    catch (e) {
      output.value = `// ❌ Invalid JSON\n${e.message}`;
    }
  }, 10);
}

function reset() {
  template.value = defaultTemplate;
  output.value = '';
}
</script>

<template>
  <div>
    <Navbar />
    <div class="grid grid-cols-12 gap-2">
      <div class="col-span-2">
        Options <br>
        <button @click="generateJson">
          Generate JSON
        </button>
        <br>
        <br>
        <button @click="reset">
          Reset
        </button>
        <br>
        <br>
        tabSize: {{ tabSize }}
        <br>
        <button @click="tabSize = 2">
          2
        </button>
        <button @click="tabSize = 4">
          4
        </button>
        <button @click="tabSize = 6">
          6
        </button>
        <button @click="tabSize = 8">
          8
        </button>
        <br>
        <br>
        <!-- insertAtCursor('Hello from Vue 3!') -->
        <button @click="insertTextAtCursor = '{{repeat(4)}}'">
          add {{ insertTextAtCursor }}
        </button>
      </div>
      <div class="col-span-5 h-[calc(100vh-70px)] overflow-auto border border-gray-300 rounded-lg">
        <CodeEditor v-model="template" :insert-text-at-cursor="insertTextAtCursor" />
      </div>

      <div class="col-span-5 h-[calc(100vh-70px)] overflow-auto border border-gray-300 rounded-lg">
        <OutputEditor v-if="output" :content="output" />
      </div>
    </div>
  </div>
</template>

<style scoped>
button {
  padding: 6px 12px;
  border-radius: 6px;
  border: 1px solid #ccc;
  cursor: pointer;
}
</style>
