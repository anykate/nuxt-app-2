<script setup>
import { useVuelidate } from "@vuelidate/core";
import { email, required } from "@vuelidate/validators";

definePageMeta({
  layout: "auth",
});

const rules = {
  email: { required, email },
  password: { required },
};

const registerInput = ref({
  email: "",
  password: "",
});

const v$ = useVuelidate(rules, registerInput);

const onSubmit = async () => {
  const isValid = await v$.value.$validate();
  if (!isValid) return;
};
</script>
<template>
  <div class="bg-white h-screen">
    <div class="flex justify-between">
      <div></div>
      <div class="w-[300px] mt-20">
        <div class="flex flex-col gap-4">
          <h1 class="text-2xl mb-3">Sign Up</h1>

          <FormError :errors="v$.email.$errors">
            <BaseInput
              v-model="registerInput.email"
              :type="'email'"
              :placeholder="'info@gmail.com'"
            />
          </FormError>

          <FormError :errors="v$.password.$errors">
            <BaseInput
              v-model="registerInput.password"
              :type="'password'"
              :placeholder="'password'"
            />
          </FormError>

          <BaseBtn :label="'Sign up'" @click="onSubmit" :loading="false" />

          <p
            class="text-sm font-normal text-center text-gray-700 dark:text-gray-500 sm:text-start"
          >
            Already have an account ?
            <NuxtLink
              to="/auth/login"
              class="text-indigo-500 hover:text-brand-600 font-semibold"
              >Sign in</NuxtLink
            >
          </p>
        </div>
      </div>
      <div></div>
    </div>
  </div>
</template>
