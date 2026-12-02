<script setup>
import { ref } from 'vue';
const option_selected= ref("Visão geral")
function selectOption(option){
    option_selected.value=option
}
</script>
<template>
    <div class="conteiner">
        <div class="menu-side">
            <div class="menu-nav-conteiner">
                <p class="menu-title">Moedinha</p>
                <nav class="menu-nav">
                    <a  
                    class="nav-option" 
                    :class="{selected:option_selected==='Visão geral'}"
                     @click="selectOption('Visão geral')">Visão geral</a>
                    <a  class="nav-option" 
                    :class="{selected:option_selected==='Transações'}"
                     @click="selectOption('Transações')">Transações</a>
                    <a  class="nav-option"
                    :class="{selected:option_selected==='Categorias'}"
                     @click="selectOption('Categorias')">Categorias</a>
                    <a  class="nav-option"
                    :class="{selected:option_selected==='Metas'}"
                     @click="selectOption('Metas')">Metas</a>
                    <a  class="nav-option"
                    :class="{selected:option_selected==='Sair'}"
                     @click="selectOption('Sair')">Sair</a>
                </nav>
            </div>
        </div>
        <div class="info-side">

        </div>
    </div>
</template>
<style scoped>
.conteiner {
    display: flex;
    height: 100vh;
}

.menu-side {
    flex: 1.2;
    background-color: #14231E;

}
.menu-nav-conteiner{
    margin-top: 36px;
    justify-self: center;
    width: min(240px,82%);
}
.menu-title{
    color: white ;
    font-weight: bold;
    font-size: 26px;
    margin-bottom: 36px;
}
.menu-nav {
    display: flex;
    flex-direction: column;
    font-size: 20px;
    gap:9px;
}

.nav-option{
    border-radius: 13px;
    padding: 16px 0 14px 18px;
    text-decoration: none;
    color:#C7D0CB;
    transition: background-color 0.3s;
}
.info-side {
    flex: 5.5;
    background-color: #F7F8F6;
}
.nav-option.selected{
    background-color: #1D795C;
    color: white;
}
</style>