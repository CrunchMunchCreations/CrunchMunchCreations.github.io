<script lang="ts">
export default {
    props: ["avatar", "url", "name"]
}
</script>

<template>
    <a :href="url" :title="name" class="mx-2 sm:mx-4 hover:brightness-125 aspect-square" target="_blank">
        <img class="bg-white rounded-full aspect-square h-16 sm:h-24" :src="`/avatars/chrunchy_teams/${avatar}.webp`">
    </a>
</template>
