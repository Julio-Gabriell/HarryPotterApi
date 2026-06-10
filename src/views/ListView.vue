<script>
import axios from 'axios'
import CharacterCard from '@/components/CharacterCard.vue'

export default {
    name: 'ListView',
    components: {
        CharacterCard
    },
    data() {
        return {
            personagens: [],
            limite: 8,
            total: 0,
            pagina: 1,
            offset: 0,
            busca: ''
        }
    },
    mounted() {
        this.listarPersonagens()
    },
    computed: {
        personagensFiltrados() {
            return this.busca
                ? this.personagens.filter((p) => p.name.toLowerCase().includes(this.busca.toLowerCase()))
                : this.personagens
        },
        totalPaginas() {
            return Math.ceil(this.total / this.limite) || 1
        },
        personagensDaPagina() {
            return this.personagensFiltrados.slice(this.offset, this.offset + this.limite)
        }
    },
    watch: {
        pagina(novaPagina) {
            this.offset = (novaPagina - 1) * this.limite
        },
        busca() {
            this.pagina = 1
        }
    },
    methods: {
        async listarPersonagens() {
            const api = axios.create({
                baseURL: 'https://hp-api.onrender.com/api/characters'
            })
            try {
                let resposta = await api.get("")
                this.personagens = resposta.data.filter((p) => p.image !== '')
                this.total = this.personagens.length
            } catch (erro) {
                console.log(erro)
            }
        },
        proximaPagina() {
            if (this.pagina < this.totalPaginas) {
                this.pagina++
            }
        },
        paginaAnterior() {
            if (this.pagina > 1) {
                this.pagina--
            }
        }
    }
}
</script>

<template>
    <div
        class="min-h-screen w-full flex items-center justify-center p-4 md:p-8 bg-slate-900 text-slate-100 transition-colors duration-300">

        <div
            class="w-full max-w-6xl bg-slate-950 rounded-2xl shadow-2xl border border-slate-800/60 p-6 md:p-8 flex flex-col justify-between">

            <header class="flex flex-col sm:flex-row items-center justify-between gap-4 mb-8 pb-6">
                <h1
                    class="text-3xl font-extrabold tracking-tight bg-gradient-to-r from-amber-500 to-yellow-600 bg-clip-text text-transparent text-center sm:text-left">
                    Personagens de Harry Potter
                </h1>

                <div class="flex items-center gap-4 w-full sm:w-auto justify-center sm:justify-end">
                    <div class="relative w-full sm:w-64">
                        <span
                            class="absolute inset-y-0 left-0 flex items-center pl-3 pointer-events-none text-slate-500">
                            <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round"
                                    d="m21 21-5.197-5.197m0 0A7.5 7.5 0 1 0 5.196 5.196a7.5 7.5 0 0 0 10.602 10.602Z" />
                            </svg>
                        </span>
                        <input
                            class="h-10 rounded-full pl-10 pr-4 w-full border border-slate-800 bg-slate-900 text-slate-100 placeholder-slate-500 focus:outline-none focus:ring-2 focus:ring-amber-500/50 focus:border-amber-500 transition-all"
                            v-model="busca" placeholder="Buscar personagem ..." type="text" />
                    </div>
                </div>
            </header>

            <main class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6 mb-8 justify-items-center">
                <CharacterCard v-for="personagem in personagensDaPagina" :key="personagem.id"
                    :personagem="personagem" />
            </main>

            <footer class="flex items-center justify-center gap-4 pt-6">
                <button @click="paginaAnterior()" :disabled="pagina === 1"
                    class="px-4 h-9 text-sm font-medium rounded-lg border border-slate-800 bg-slate-900 hover:bg-slate-800 disabled:opacity-50 disabled:pointer-events-none transition-colors text-slate-300">
                    Anterior
                </button>

                <span class="text-sm font-semibold text-slate-400">
                    Página {{ pagina }} de {{ totalPaginas }}
                </span>

                <button @click="proximaPagina()" :disabled="pagina === totalPaginas"
                    class="px-4 h-9 text-sm font-medium rounded-lg border border-slate-800 bg-slate-900 hover:bg-slate-800 disabled:opacity-50 disabled:pointer-events-none transition-colors text-slate-300">
                    Próxima
                </button>
            </footer>

        </div>
    </div>
</template>