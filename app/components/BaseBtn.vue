<script setup>
defineProps(["loading", "label"]);
</script>

<template>
  <button
    class="rounded mb-2 text-sm font-semibold flex justify-center bg-indigo-500 text-white py-2 px-4 items-center gap-2 disabled:opacity-50 disabled:cursor-not-allowed"
    :disabled="loading"
  >
    <svg
      v-show="loading"
      class="animate-spin h-5 w-5 text-white"
      xmlns="http://www.w3.org/2000/svg"
      fill="none"
      viewBox="0 0 24 24"
    >
      <circle
        class="opacity-25"
        cx="12"
        cy="12"
        r="10"
        stroke="currentColor"
        stroke-width="4"
      ></circle>
      <path
        class="opacity-75"
        fill="currentColor"
        d="M4 12a8 8 0 018-8v4l3-3-3-3v4a8 8 0 00-8 8z"
      ></path>
    </svg>
    {{ label }}
  </button>
</template>

<style scoped></style>
