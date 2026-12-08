<template>
  <div>
    <q-card-section align="right">
      <div class="font-custom">
        <q-btn
          :color="buttonColor"
          :label="$t('formRamal.confirm')"
          @click="$emit('confirm')"
        />
      </div>
    </q-card-section>
  </div>
</template>

<script setup lang="ts">
const layout = computed(() => getLayout());

const buttonColor = computed(() => {
  if (layout.value === "CIRON") return "orange-14";
  if (layout.value === "ELYTE") return "elyte";
  return "green";
});
</script>
