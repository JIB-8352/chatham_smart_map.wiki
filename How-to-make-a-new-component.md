What to do to make a new component

1. Make a new file with extension .vue under the src/components folder (eg. Sanskriti.vue)
2. In App.vue, say  - import Sanskriti from ‘./components/Sanskriti.vue’
3. In the same file, under export default, add the component name in components:
`(eg. Mapbox,
     Sanskriti)`
4. Add it as a tag under `<template>` (The most basic way is to just say `<Sanskriti></Sanskriti>`)
