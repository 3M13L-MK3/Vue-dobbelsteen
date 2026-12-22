<script setup>

import { ref } from 'vue'

const uitslag = ref('Nog niet gegooid')

function gooiDobbelsteen() {
  console.log('gegooid')
  const willekeurig = Math.random() * 6
  const afgerond = Math.floor(willekeurig)
  uitslag.value = afgerond + 1
}
</script>
<template>


<h1> </h1>

<button @click="gooiDobbelsteen"> Gooien </button>

<p class="uitslag" :class="`worp-${uitslag}`" aria-live="polite">
  {{ uitslag }}
</p>


</template>

<style scoped>
:global(body) {
  display: block;
  margin: 0;
  background: radial-gradient(ellipse at top, #203b65, #0b1120 65%);
  color: #f1f5ff;
  font-family: system-ui, sans-serif;
}

:global(#app) {
  display: grid;
  place-items: center;
  box-sizing: border-box;
  width: 100%;
  max-width: none;
  min-height: 100vh;
  min-height: 100dvh;
  padding: 1.25rem;
}

.dobbelkaart {
  box-sizing: border-box;
  width: min(100%, 24rem);
  padding: clamp(1.25rem, 5vw, 2rem);
  border: 1px solid #33476b;
  border-radius: 1.5rem;
  background: #111d33;
  box-shadow: 0 1.5rem 4rem #05091488;
  text-align: center;
}

.dobbelkaart h1 {
  margin: 0 0 1.25rem;
  font-size: 1.6rem;
  font-weight: 750;
}

.uitslag {
  display: grid;
  place-items: center;
  min-height: 8rem;
  margin: 0 0 1.25rem;
  padding: 0.75rem;
  border: 1px solid #355784;
  border-radius: 1rem;
  background: #0c1527;
  color: #b7d4ff;
  font-size: clamp(1.5rem, 8vw, 3rem);
  font-weight: 800;
  line-height: 1.15;
  font-variant-numeric: tabular-nums;
}

.gooi-knop {
  width: 100%;
  padding: 0.85rem 1rem;
  border: 0;
  border-radius: 0.75rem;
  background: #365ee8;
  color: #fff;
  font: inherit;
  font-weight: 700;
  cursor: pointer;
}

.gooi-knop:hover {
  background: #2850d5;
}

.gooi-knop:active {
  transform: translateY(1px);
}

.gooi-knop:focus-visible {
  outline: 3px solid #b7d4ff;
  outline-offset: 4px;
}

.uitslag:is(.worp-1, .worp-2, .worp-3, .worp-4, .worp-5, .worp-6) {
  font-size: clamp(4.5rem, 16vw, 7rem);
  line-height: 1;
}

.worp-1 { color: #ff8296; }
.worp-2 { color: #ffb56b; }
.worp-3 { color: #ffe66d; }
.worp-4 { color: #7ce8a4; }
.worp-5 { color: #75caff; }
.worp-6 { color: #c9a0ff; }

</style>