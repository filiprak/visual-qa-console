<template>
    <div class="p-12 flex justify-center">
        <div class="max-w-[1600px] grow">
            <div class="my-8">
                <h1 class="text-5xl font-semibold">Pipelines</h1>
                <p class="text-muted-color mt-2">
                    Track automated screenshot comparisons and regression test runs
                </p>
            </div>
            <h2 class="text-2xl font-semibold mt-4">Master</h2>
            <PipelinesTable :query="masterQuery"
                            :perPage="10" />
            <h2 class="text-2xl font-semibold mt-10">Other branches</h2>
            <PipelinesTable :query="otherQuery" />
        </div>
    </div>
</template>
<script setup lang="ts">
import PipelinesTable from '../blocks/PipelinesTable.vue';

const MASTER_BRANCH = 'master';

const masterQuery = { branch_name: MASTER_BRANCH };
const otherQuery = { branch_name: { $ne: MASTER_BRANCH } };
</script>
