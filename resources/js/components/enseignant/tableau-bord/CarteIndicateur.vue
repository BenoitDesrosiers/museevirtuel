<script setup lang="ts">
import { Link } from '@inertiajs/vue3';
import { ArrowRight } from 'lucide-vue-next';
import type { Component } from 'vue';
import { Card } from '@/components/ui/card';

defineProps<{
    icone: Component;
    libelle: string;
    valeur: number | string;
    href: string;
    detail?: string;
    // Met le détail en évidence quand il signale quelque chose à traiter
    alerte?: boolean;
}>();
</script>

<template>
    <Card
        class="h-full gap-1.5 px-5 py-4 transition-colors group-hover:border-primary/50 group-hover:bg-accent/50"
    >
        <div
            class="flex items-center justify-between text-sm font-medium text-muted-foreground"
        >
            <span>{{ libelle }}</span>
            <component :is="icone" class="size-4 opacity-70" />
        </div>
        <div class="text-3xl leading-tight font-bold tracking-tight">
            {{ valeur }}
        </div>
        <div
            v-if="detail"
            class="text-xs"
            :class="
                alerte
                    ? 'font-semibold text-amber-600 dark:text-amber-400'
                    : 'text-muted-foreground'
            "
        >
            {{ detail }}
        </div>
        <div class="flex justify-end">
            <Link
                :href="href"
                class="inline-flex items-center gap-1.5 text-sm text-white-500 bg-green-500 p-1 rounded rounded-2
                hover:bg-gray-400 text-gray-800 font-bold py-2 px-4 cursor-pointer"
            >
                Consulter
                <ArrowRight
                    class="size-4 transition-transform group-hover:translate-x-0.5"
                />
            </Link>
        </div>
    </Card>
</template>
