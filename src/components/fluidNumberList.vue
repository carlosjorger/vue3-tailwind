<script setup lang="ts">
import { ref } from "vue";
import { useDragAndDrop } from "fluid-dnd/vue";


defineProps<{ msg: string }>();
const toggleChildrenClass = (element :HTMLElement | undefined, className: string, force?: boolean)=>{
  const children = element?.children
    if(children){
      for (const child of children) {
       child.classList.toggle(className, force) 
      }
    }
}
const list = ref([1, 2, 3, 4, 5]);
const [ parent ] = useDragAndDrop(list, {
  onDragStart: () => {
    toggleChildrenClass(parent.value, 'transition-transform', false)
  },
  onDragEnd: () => {
    toggleChildrenClass(parent.value, 'transition-transform', true)
  }
});
</script>

<template>
  <h1>{{ msg }}</h1>
  <ul ref="parent" class="number-list">
    <li class="number hover:-translate-y-2 transition-transform" v-for="(element, index) in list" :key="element" :index="index">
      {{ element }}
    </li>
  </ul>
</template>

<style scoped>
.number {
  border-style: solid;
  padding-left: 5px;
  margin-top: 0.25rem;
  border-width: 2px;
}
.number-list {
  display: block;
  padding: 10px;
}
</style>
