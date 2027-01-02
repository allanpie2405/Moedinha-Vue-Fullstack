<script setup>
import { computed, ref } from "vue";
import SideMenu from "../components/SideMenu.vue"

const categories = [
    'Comida',
    'Transporte',
    'Lazer',
    'Estudos',
    'Jogos'
]
const spend_category_data = [{
    name: 'Gastos',
    data: [480, 100, 500, 290, 50]
}]
const category_graphic_chartOptions = {
    chart: {
        type: 'bar',
        toolbar: {
            tools: {
                download: false
            }
        }
    },
    title: {
        text: 'Gastos por categoria',
        align: 'left',
        style: {
            fontSize: '24px',
            fontWeight: 600,
            color: '#17231F'
        }
    },
    xaxis: {
        categories: categories
    },
    grid: {
        show: false
    },
    dataLabels: {
        enabled: false
    },
    plotOptions: {
        bar: {
            horizontal: true,
            barHeight: 15,
            borderRadiusApplication: 'end',
            borderRadius: 7.5

        },
    },
    colors: ['#1D795C'],

}
const goals_data = [{
    id: 1,
    name: 'Viagem para o Sana',
    target: 231,
    current: 50
}, {
    id: 2,
    name: 'comprar 16 Ram ddr5',
    target: 700,
    current: 200
}, {
    id: 3,
    name: 'Aniversario',
    target: 400,
    current: 150.30
},
{
    id: 4,
    name: 'Tenis de corrida',
    target: 400,
    current: 450
},
{
    id: 5,
    name: 'bolo de aniversario',
    target: -20,
    current: 100
}]
const selectedGoal = ref(1)
const currentGoal = computed(() => {
    return goals_data.find(goal => goal.id === selectedGoal.value)
})
const goalProgress = computed(() => {
    if (!currentGoal.value) return null
    const { target, current } = currentGoal.value
    return {
        target:target,
        saved: current,
        remaining: Math.max(target - current, 0),
        porcentage: target > 0 ? Math.min((current / target) * 100, 100) : 0
    }
})
const goal_series = computed(() => {
    if (!goalProgress.value) return []
    return [
        {
            name: 'Guardado',
            data: [goalProgress.value.saved]
        },
        {
            name: 'Restante',
            data: [goalProgress.value.remaining]
        }
    ]
})
const goal_chartOptions = {
    chart: {
        type: 'bar',
        stacked: true,
        stackType: "100%",
        sparkline: {
            enabled: true
        },
        toolbar: {
            tools: {
                download: false
            }
        }

    },
    grid: {
        show: false,
        padding: {
            left: 0,
            right: 0,
            top: 0,
            bottom: 0
        },
    },
    plotOptions: {
        bar: {
            horizontal: true,
            borderRadiusApplication: 'end',
            borderRadius: 7.5

        }
    },
    colors: ['#1D795C', '#E9EFEB'],
    dataLabels: {
        enabled: false
    },

    xaxis: {
        max: 100,
        labels: {
            show: false,
            minWidth: 0,
            maxWidth: 0
        },
        axisBorder: {
            show: false
        },
        axisTicks: {
            show: false
        }
    },

    yaxis: {
        show: false,
        axisBorder: {
            show: false
        },
        axisTicks: {
            show: false
        }
    },

    legend: {
        show: false
    }

}

const currentDate = new Date()
const monthYear = currentDate.toLocaleDateString('pt-BR', {
    month: 'long',
    year: "numeric"
})
</script>
<template>
    <div class="conteiner">
        <div class="menu-side">
            <SideMenu currentSelected="Visão geral" />
        </div>
        <div class="info-side">
            <div class="content-conteiner">
                <div class="top-bar">
                    <div>
                        <h2 class="title">Visão geral</h2>
                        <p class="monthYear">{{ monthYear }}</p>
                    </div>
                    <button class="button-add-transaction" @click="">+ Nova transição</button>
                </div>
                <div class="dashboard-conteiner">
                    <div class="info-card balance">
                        <p>Saldo do mês</p>
                        <h2>R$ 1.840,00</h2>
                    </div>

                    <div class="info-card salary">
                        <p>Receitas</p>
                        <h2>R$ 3.200,00</h2>
                    </div>

                    <div class="info-card spent">
                        <p>Despesas</p>
                        <h2>R$ 1.360,00</h2>
                    </div>

                    <div class="category-spent-card ">
                        <div class="category-graphic-conteiner">
                            <apexchart type="bar" height="auto" :options="category_graphic_chartOptions"
                                :series="spend_category_data">

                            </apexchart>
                        </div>
                    </div>

                    <div class="info-card Goal-card ">
                        <div class="goal-graphic-conteiner">
                            <div class="goal-title-conteiner"> 
                                <h2 class="goal-standard-title">Meta:</h2>
                            <select class="goal-selected-name" v-model="selectedGoal">
                                <option v-for="goal in goals_data" :key="goal.id" :value="goal.id">{{goal.name}}</option>
                            </select>
                        </div>
                            <p class="goal-porcentage">{{goalProgress.porcentage.toFixed(2)}}%</p>
                            <apexchart v-if="goal_series.length > 0" class="goal-graphic" type="bar" height="20" width="100%"
                                :options="goal_chartOptions" :series="goal_series">
                            </apexchart>
                            <p class="goal-info-text">R$ {{ goalProgress.saved }} de R$ {{ goalProgress.target }}</p>
                        </div>
                    </div>

                    <div class="last-transations-card ">

                    </div>

                </div>
            </div>
        </div>
    </div>
</template>
<style scoped>
.content-conteiner {
    width: min(1200px, 91%);
}

.dashboard-conteiner {
    width: 100%;
    margin-top: 30px;
    display: grid;
    grid-template-columns: repeat(6, 1fr);
    gap: 30px;
}

.info-card {
    background-color: #FFFFFF;
    padding: 32px 0 29px 30px;
    border-radius: 20px;
}

.info-card > p {
    font-size: 18px;
}

.info-card > h2 {
    font-size: 30px;
    font-weight: bold;
}

.balance,
.salary,
.spent {
    grid-column: span 2;
}

.category-spent-card,
.Goal-card {
    grid-column: span 3;
}

.Goal-card {
    align-self: start;
}

.category-spent-card {
    background-color: #FFFFFF;
    border-radius: 20px;
}

.category-graphic-conteiner {
    padding: 30px;
}

.salary h2 {
    color: #1D795C;
}

.spent h2 {
    color: #B34935;
}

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
    display: flex;
    flex-direction: column;
    align-items: center;
}

.top-bar {
    margin-top: 44px;
    display: flex;
    justify-content: space-between;
}

.title {
    font-size: 36px;
    font-weight: bold;
    color: #17231F;
}

.monthYear {
    font-size: 18px;
    color: #64716A;
    font-weight: 400;
}

.button-add-transaction {
    padding: 17px 30px;
    background-color: #1D795C;
    border: none;
    border-radius: 13px;
    color: white;
    font-size: 18px;
    cursor: pointer;
    transition: background-color 1s;
}

.goal-graphic-conteiner {
    width: min(480px, 88%);
    display: flex;
    flex-direction: column;
    justify-content: center;
}
.goal-title-conteiner{
    display: flex;
    flex-direction: row;
    margin-bottom: 20px;
}
.goal-selected-name{
    font-size: 24px;
    font-weight: 700;
    border: none;
}

.goal-selected-name:focus {
    outline: none;
}
.goal-info-text{
    color: #64716A;
    margin-top: 15px;
}
.goal-standard-title{
    font-size: 24px;
    font-weight: 700;
}
.goal-porcentage{
    margin-bottom: 15px;
}

</style>