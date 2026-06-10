<script>
import { useRoute } from 'vue-router'
import axios from 'axios'

export default {
    name: 'DetailsView',
    data() {
        return {
            personagem: null,
            imageUrl: ''
        }
    },
    mounted() {
        let route = useRoute()
        this.buscarDetalhesPersonagem(route.params.id)
    },
    methods: {
        async buscarDetalhesPersonagem(id) {
            const api = axios.create({
                baseURL: 'https://hp-api.onrender.com/api/character'
            })
            try {
                let resposta = await api.get(`/${id}`)
                this.personagem = resposta.data[0]
                this.imageUrl = this.personagem.image || ''
            } catch (erro) {
                console.log(erro)
            }
        }
    }
}
</script>

<template>
    <div
        class="min-h-screen w-full flex items-center justify-center bg-slate-50 dark:bg-slate-950 text-slate-900 dark:text-slate-100 transition-colors duration-300 p-6">
        <div class="container mx-auto max-w-4xl">

            <div class="flex justify-start py-5">
                <button @click="$router.back()"
                    class="flex items-center gap-2 px-4 h-10 text-sm font-semibold rounded-lg border border-slate-800 bg-slate-950 text-slate-300 hover:bg-slate-800 hover:text-slate-100 transition-all focus:outline-none focus:ring-2 focus:ring-amber-500/50 active:scale-[0.98]">
                    <svg class="h-4 w-4 text-amber-500" fill="none" viewBox="0 0 24 24" stroke-width="2.5"
                        stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M10.5 19.5 3 12m0 0 7.5-7.5M3 12h18" />
                    </svg>
                    Voltar
                </button>
            </div>

            <div v-if="personagem"
                class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl shadow-xl overflow-hidden flex flex-col md:flex-row transition-all">

                <div
                    class="md:w-1/3 bg-slate-200 dark:bg-slate-800 flex items-center justify-center relative min-h-[350px] md:min-h-0">
                    <img :src="imageUrl" :alt="personagem.name"
                        class="w-full h-full object-cover max-h-[500px] md:max-h-none" />
                </div>

                <div class="p-6 md:p-8 flex-1 flex flex-col justify-between">
                    <div>
                        <h2
                            class="text-3xl font-extrabold py-5 m-6 tracking-tight bg-gradient-to-r from-amber-500 to-yellow-600 bg-clip-text text-transparent">
                            {{ personagem.name }}
                        </h2>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div
                                class="p-3 bg-slate-50 dark:bg-slate-950/50 rounded-xl border border-slate-100 dark:border-slate-800/60">
                                <span
                                    class="block text-xs font-semibold uppercase tracking-wider text-slate-400 dark:text-slate-500 mb-1">Casa</span>
                                <span class="text-sm font-medium">{{ personagem.house || 'Não informada' }}</span>
                            </div>

                            <div
                                class="p-3 bg-slate-50 dark:bg-slate-950/50 rounded-xl border border-slate-100 dark:border-slate-800/60">
                                <span
                                    class="block text-xs font-semibold uppercase tracking-wider text-slate-400 dark:text-slate-500 mb-1">Data
                                    de Nascimento</span>
                                <span class="text-sm font-medium">{{ personagem.dateOfBirth || 'Desconhecida' }}</span>
                            </div>

                            <div
                                class="p-3 bg-slate-50 dark:bg-slate-950/50 rounded-xl border border-slate-100 dark:border-slate-800/60">
                                <span
                                    class="block text-xs font-semibold uppercase tracking-wider text-slate-400 dark:text-slate-500 mb-1">Espécie</span>
                                <span class="text-sm font-medium capitalize">{{ personagem.species }}</span>
                            </div>

                            <div
                                class="p-3 bg-slate-50 dark:bg-slate-950/50 rounded-xl border border-slate-100 dark:border-slate-800/60">
                                <span
                                    class="block text-xs font-semibold uppercase tracking-wider text-slate-400 dark:text-slate-500 mb-1">Gênero</span>
                                <span class="text-sm font-medium capitalize">{{ personagem.gender }}</span>
                            </div>

                            <div
                                class="p-3 bg-slate-50 dark:bg-slate-950/50 rounded-xl border border-slate-100 dark:border-slate-800/60">
                                <span
                                    class="block text-xs font-semibold uppercase tracking-wider text-slate-400 dark:text-slate-500 mb-1">Patrono</span>
                                <span class="text-sm font-medium capitalize">{{ personagem.patronus || 'Nenhum'
                                    }}</span>
                            </div>

                            <div
                                class="p-3 bg-slate-50 dark:bg-slate-950/50 rounded-xl border border-slate-100 dark:border-slate-800/60">
                                <span
                                    class="block text-xs font-semibold uppercase tracking-wider text-slate-400 dark:text-slate-500 mb-1">Ator
                                    / Atriz</span>
                                <span class="text-sm font-medium">{{ personagem.actor || 'Não listado' }}</span>
                            </div>
                        </div>
                    </div>

                </div>

            </div>

            <div v-else class="flex flex-col items-center justify-center py-20 text-slate-400 dark:text-slate-500">
                <svg class="animate-spin h-8 w-8 mb-4 text-amber-500" fill="none" viewBox="0 0 24 24">
                    <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                    <path class="opacity-75" fill="currentColor"
                        d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z">
                    </path>
                </svg>
                <p class="text-sm font-medium">Buscando detalhes do bruxo...</p>
            </div>

        </div>
    </div>
</template>