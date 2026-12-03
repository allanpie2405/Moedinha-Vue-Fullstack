<script setup>
import SideMenu from "../components/SideMenu.vue"
</script>
<template>
    <div class="conteiner">
        <div class="menu-side">
            <SideMenu currentSelected="Sair"/>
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

.info-side {
    flex: 5.5;
    background-color: #F7F8F6;
}
</style>