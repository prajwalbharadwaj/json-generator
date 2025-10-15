<script setup>
import { json } from '@codemirror/lang-json';
import { EditorState } from '@codemirror/state';
import { basicSetup, EditorView } from 'codemirror';
import { onMounted, ref } from 'vue';

const editor = ref(null);
// const code = `console.log("Hello Vue + CodeMirror!");`;
const code = JSON.stringify(
  [
    {
      _id: '68ef35c4371e783b2d272bf0',
      index: 0,
      guid: '894506af-397a-4ca9-8104-f66c49711b44',
      isActive: false,
      balance: '$1,248.54',
      picture: 'http://placehold.it/32x32',
      age: 26,
      type: 'b',
      eyeColor: 'brown',
      name: 'Skinner Mooney',
      gender: 'male',
      company: 'NETPLODE',
      email: 'skinnermooney@netplode.com',
      phone: '+1 (896) 421-2464',
      address: '278 Henderson Walk, Lorraine, Nebraska, 4847',
      about: 'Est sit dolore esse consequat Lorem cillum irure quis enim est. Cillum cillum ut eiusmod reprehenderit commodo proident proident nostrud. Deserunt ut ex in duis. Quis mollit quis veniam pariatur proident culpa ipsum anim. Duis sit cupidatat cillum cillum ea voluptate Lorem aliqua nisi. Ipsum ut excepteur sit cupidatat exercitation cupidatat reprehenderit sunt amet. Ipsum eiusmod aliqua excepteur ad cillum non Lorem cillum non sunt ad nostrud labore cupidatat.\r\n',
      registered: '2017-08-30T08:51:55 -06:-30',
      latitude: -13.651628,
      longitude: -147.395875,
      tags: [
        'adipisicing',
        'velit',
        'ipsum',
        'non',
        'deserunt',
        'voluptate',
        'dolore',
      ],
      friends: [
        {
          id: 0,
          name: 'Mccray Hill',
        },
        {
          id: 1,
          name: 'Concepcion Herrera',
        },
        {
          id: 2,
          name: 'Meagan Gallegos',
        },
      ],
      greeting: 'Hello, Skinner Mooney! You have 10 unread messages.',
      favoriteFruit: 'strawberry',
    },
    {
      _id: '68ef35c4b80903d86abc91ba',
      index: 1,
      guid: '50583286-8079-437a-92ca-922915a7cd52',
      isActive: true,
      balance: '$1,776.70',
      picture: 'http://placehold.it/32x32',
      age: 37,
      type: 'c',
      eyeColor: 'brown',
      name: 'Hill Vaughan',
      gender: 'male',
      company: 'INSECTUS',
      email: 'hillvaughan@insectus.com',
      phone: '+1 (969) 480-3857',
      address: '724 Winthrop Street, Cannondale, South Dakota, 1294',
      about: 'Nisi nostrud qui ut ex incididunt elit. Cupidatat voluptate ut qui consequat. Ut ipsum occaecat pariatur dolor velit mollit magna laborum quis. Nulla anim amet elit ullamco est adipisicing sint tempor pariatur proident Lorem. Aute mollit labore laboris consectetur duis dolore veniam aliquip. Non ad commodo pariatur ut magna officia incididunt. Reprehenderit laboris aute duis proident.\r\n',
      registered: '2014-04-09T06:23:37 -06:-30',
      latitude: 46.150776,
      longitude: 25.364742,
      tags: [
        'officia',
        'est',
        'ad',
        'adipisicing',
        'amet',
        'qui',
        'consequat',
      ],
      friends: [
        {
          id: 0,
          name: 'Hancock Chan',
        },
        {
          id: 1,
          name: 'Winters Perez',
        },
        {
          id: 2,
          name: 'Molly Le',
        },
      ],
      greeting: 'Hello, Hill Vaughan! You have 3 unread messages.',
      favoriteFruit: 'banana',
    },
    {
      _id: '68ef35c42d1e13f764efb1a5',
      index: 2,
      guid: 'ab144e21-b767-48da-a3be-47954020b6cb',
      isActive: true,
      balance: '$3,225.15',
      picture: 'http://placehold.it/32x32',
      age: 37,
      type: 'a',
      eyeColor: 'blue',
      name: 'Wheeler Barker',
      gender: 'male',
      company: 'ELPRO',
      email: 'wheelerbarker@elpro.com',
      phone: '+1 (900) 443-2962',
      address: '331 Fay Court, Irwin, Georgia, 266',
      about: 'Aliquip nostrud magna est proident aliqua irure. Duis excepteur nisi qui reprehenderit exercitation velit quis enim deserunt. Officia aliquip irure quis ea officia do in. Culpa est aliqua do dolore dolor aliqua cupidatat. Est cillum id in magna pariatur. Dolor est amet commodo duis ad nisi ad fugiat reprehenderit aliqua esse. Enim ad magna id Lorem cillum proident Lorem occaecat fugiat laboris non.\r\n',
      registered: '2019-07-12T10:56:19 -06:-30',
      latitude: -56.906136,
      longitude: 114.695014,
      tags: [
        'dolore',
        'consectetur',
        'cupidatat',
        'pariatur',
        'reprehenderit',
        'proident',
        'aliqua',
      ],
      friends: [
        {
          id: 0,
          name: 'Brittany Howe',
        },
        {
          id: 1,
          name: 'Dee Warren',
        },
        {
          id: 2,
          name: 'Amy Kirk',
        },
      ],
      greeting: 'Hello, Wheeler Barker! You have 7 unread messages.',
      favoriteFruit: 'banana',
    },
    {
      _id: '68ef35c41bd8cd2b6de1ffe6',
      index: 3,
      guid: '910601b9-6b82-41d9-89d7-0dc2ca643aff',
      isActive: true,
      balance: '$3,635.46',
      picture: 'http://placehold.it/32x32',
      age: 24,
      type: 'c',
      eyeColor: 'brown',
      name: 'Pugh Mcfadden',
      gender: 'male',
      company: 'KRAG',
      email: 'pughmcfadden@krag.com',
      phone: '+1 (853) 482-3191',
      address: '889 Amber Street, Bowmansville, Virginia, 2723',
      about: 'Pariatur ut ullamco et enim ipsum nostrud minim et laborum pariatur esse consectetur. Tempor consectetur officia cillum officia fugiat quis ipsum commodo. Pariatur et ea sint aliqua do anim magna ipsum commodo. Enim laborum elit eiusmod incididunt qui adipisicing tempor tempor laborum nulla veniam quis. Aliquip proident amet pariatur minim anim. Incididunt deserunt ipsum veniam pariatur quis consequat elit deserunt. Veniam pariatur voluptate irure dolore anim dolore nulla aliquip duis mollit minim nostrud.\r\n',
      registered: '2024-12-20T11:15:35 -06:-30',
      latitude: -29.535112,
      longitude: -74.417184,
      tags: [
        'fugiat',
        'Lorem',
        'occaecat',
        'sunt',
        'do',
        'officia',
        'veniam',
      ],
      friends: [
        {
          id: 0,
          name: 'Carver Romero',
        },
        {
          id: 1,
          name: 'Velazquez Moses',
        },
        {
          id: 2,
          name: 'Theresa Hutchinson',
        },
      ],
      greeting: 'Hello, Pugh Mcfadden! You have 2 unread messages.',
      favoriteFruit: 'strawberry',
    },
    {
      _id: '68ef35c4e537c2bedbdc1e47',
      index: 4,
      guid: '19751664-e777-4966-a7f8-6bd086e22a03',
      isActive: false,
      balance: '$3,802.01',
      picture: 'http://placehold.it/32x32',
      age: 26,
      type: 'c',
      eyeColor: 'blue',
      name: 'Joanne Ramirez',
      gender: 'female',
      company: 'QIMONK',
      email: 'joanneramirez@qimonk.com',
      phone: '+1 (885) 423-2418',
      address: '277 Metrotech Courtr, Maybell, New Jersey, 6962',
      about: 'Voluptate incididunt ullamco cillum eiusmod eiusmod exercitation fugiat. Cillum labore officia sint et in consectetur. Fugiat aliqua enim cupidatat velit.\r\n',
      registered: '2024-10-10T05:42:50 -06:-30',
      latitude: -51.795658,
      longitude: 114.5482,
      tags: [
        'in',
        'amet',
        'voluptate',
        'dolore',
        'reprehenderit',
        'amet',
        'Lorem',
      ],
      friends: [
        {
          id: 0,
          name: 'Sosa Bernard',
        },
        {
          id: 1,
          name: 'Rochelle Meyers',
        },
        {
          id: 2,
          name: 'Fox Bartlett',
        },
      ],
      greeting: 'Hello, Joanne Ramirez! You have 5 unread messages.',
      favoriteFruit: 'banana',
    },
  ],
  null,
  2,
);

// function createEditor(parent, initialCode) {
//   const state = EditorState.create({
//     doc: initialCode,
//     extensions: [basicSetup, javascript()],
//   });

//   // Return instance instead of `new EditorView`
//   return EditorView.fromState(state, { parent });
// }

// onMounted(() => {
//   view = createEditor(editor.value, `console.log("Hello CodeMirror without new!");`);
// });

onMounted(() => {
  new EditorView({
    state: EditorState.create({
      doc: code,
      extensions: [basicSetup, json()],
    }),
    parent: editor.value,
  });
});
// npm install @codemirror/lang-html @codemirror/lang-css @codemirror/theme-one-dark

// import { oneDark } from '@codemirror/theme-one-dark'
// extensions: [basicSetup, javascript(), oneDark]
</script>

<template>
  <div ref="editor" />
</template>

<style>
.cm-editor {
  /* border: 1px solid #ccc; */
  border: 0;
  /* border-radius: 6px; */
  /* min-height: 200px; */
  font-size: 14px;
}

/* .cm-editor.cm-focused { outline: 2px solid blue } */
</style>
