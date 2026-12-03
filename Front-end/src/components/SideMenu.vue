<script setup>
import { ref } from 'vue';
const current = defineProps({currentSelected: String})
const option_selected = ref(current.currentSelected)
function selectOption(option) {
    option_selected.value = option
}
</script>
<template>
    <div class="menu-nav-conteiner">
        <p class="menu-title">Moedinha</p>
        <nav class="menu-nav">
            <a class="nav-option" :class="{ selected: option_selected === 'Visão geral' }"
                @click="selectOption('Visão geral')">Visão geral</a>
            <a class="nav-option" :class="{ selected: option_selected === 'Transações' }"
                @click="selectOption('Transações')">Transações</a>
            <a class="nav-option" :class="{ selected: option_selected === 'Categorias' }"
                @click="selectOption('Categorias')">Categorias</a>
            <a class="nav-option" :class="{ selected: option_selected === 'Metas' }"
                @click="selectOption('Metas')">Metas</a>
            <a class="nav-option" :class="{ selected: option_selected === 'Sair' }"
                @click="selectOption('Sair')">Sair</a>
        </nav>
    </div>
</template>
<style scoped>
.menu-nav-conteiner {
    margin-top: 36px;
    justify-self: center;
    width: min(240px, 82%);
}

.menu-title {
    color: white;
    font-weight: bold;
    font-size: 26px;
    margin-bottom: 36px;
}

.menu-nav {
    display: flex;
    flex-direction: column;
    font-size: 20px;
    gap: 9px;
}

.nav-option {
    border-radius: 13px;
    padding: 16px 0 14px 18px;
    text-decoration: none;
    color: #C7D0CB;
    transition: background-color 0.3s;
}

.nav-option.selected {
    background-color: #1D795C;
    color: white;
}
</style>