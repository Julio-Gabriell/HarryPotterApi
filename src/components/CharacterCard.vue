<script lang="ts">
export default {
    name: 'CharacterCard',
    props: {
        personagem: {
            type: Object,
            required: true
        }
    },
    methods: {
        getHouseColor(house: string) {
            const h = house?.toLowerCase();
            if (h === 'gryffindor') return 'bg-red-500/10 text-red-400 border-red-500/20';
            if (h === 'slytherin') return 'bg-emerald-500/10 text-emerald-400 border-emerald-500/20';
            if (h === 'ravenclaw') return 'bg-blue-500/10 text-blue-400 border-blue-500/20';
            if (h === 'hufflepuff') return 'bg-amber-500/10 text-amber-400 border-amber-500/20';
            return 'bg-slate-500/10 text-slate-400 border-slate-500/20';
        }
    }
}
</script>

<template>
    <div
        class="group w-full max-w-[280px] bg-slate-900 border border-slate-800 rounded-xl overflow-hidden shadow-lg transition-all duration-300 hover:-translate-y-1 hover:shadow-2xl hover:border-amber-500/30 flex flex-col justify-between">

        <div class="relative aspect-[3/4] w-full overflow-hidden bg-slate-950 flex items-center justify-center">
            <img :src="personagem?.image" :alt="personagem?.name"
                class="w-full h-full object-cover object-top transition-transform duration-500 group-hover:scale-105"
                loading="lazy" />
            <div class="absolute inset-0 bg-gradient-to-t from-slate-900 via-transparent to-transparent opacity-60">
            </div>
        </div>

        <div class="p-4 flex flex-col flex-grow justify-between gap-4">
            <div class="space-y-2">
                <h3
                    class="text-lg font-bold text-slate-100 tracking-tight line-clamp-1 group-hover:text-amber-400 transition-colors">
                    {{ personagem?.name }}
                </h3>

                <div class="flex">
                    <span class="text-xs font-semibold px-2.5 py-0.5 rounded-full border"
                        :class="getHouseColor(personagem?.house)">
                        {{ personagem?.house || 'Sem Casa' }}
                    </span>
                </div>
            </div>

            <button @click="$router.push({ name: 'personagem-detalhes', params: { id: personagem?.id } })"
                class="w-full h-9 text-xs font-semibold rounded-lg bg-slate-800 hover:bg-amber-500 text-slate-200 hover:text-slate-950 transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-amber-500/50 flex items-center justify-center gap-1 active:scale-[0.98]">
                Ver Detalhes
                <svg class="h-3.5 w-3.5 transition-transform group-hover:translate-x-0.5" fill="none"
                    viewBox="0 0 24 24" stroke-width="2.5" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5 21 12m0 0-7.5 7.5M21 12H3" />
                </svg>
            </button>
        </div>

    </div>
</template>