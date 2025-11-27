<template lang="pug">
root-layout
  template(#sidebar)
    form.form
      fieldset.fieldset.mb-2
        label.text-base(for="image-string") Paste the Base64 string:
        div(:style="inputStyle")
          codemirror#image-string(
            v-model="text",
            :extensions="[EditorView.lineWrapping]",
            :style="inputStyle"
          )
      .flex.flex-wrap.gap-2
        button.btn.btn-primary(
          @click="download",
          type="button",
          :disabled="btnDisabled"
        ) #[icon(name="bi:download")] Download image
        button.btn.btn-secondary(
          @click="copyImageToClipboard",
          type="button",
          :disabled="btnDisabled || imageCopied"
        ) #[icon(name="bi:clipboard")] {{ imageCopied ? "Copied" : "Copy image (Ctrl+C)" }}
        button.btn(@click="clearInput", type="button", :disabled="btnDisabled") #[icon(name="material-symbols:clear-all")] Clear field
  template(#image)
    image-decoder(:text="text", :url="url")
</template>

<script setup lang="ts">
import { Codemirror } from "vue-codemirror";
import { EditorView } from "codemirror";
import { useMagicKeys } from "@vueuse/core";

useSeoMeta({
  title: "Base 64 Image Viewer",
  description: "Online Base64 image viewer",
});

const text = ref("");
const btnDisabled = computed(() => text.value === "");
const imageCopied = ref(false);

const url = computed(() => {
  const hasType = text.value.indexOf("base64,") !== -1;
  const processedValue = hasType ? text.value.split("base64,")[1] : text.value;

  return `data:image/png;base64, ${processedValue}`;
});

function clearInput() {
  text.value = "";
}

async function download() {
  const canvas = document.createElement("canvas");
  const ctx = canvas.getContext("2d");

  if (!ctx) {
    return;
  }

  const img = await useImage(url.value);

  ctx.canvas.width = img.width;
  ctx.canvas.height = img.height;
  ctx.drawImage(img, 0, 0);

  canvas.toBlob((blob) => {
    if (!blob) {
      console.error("Error converting image to Blob");

      return;
    }

    useDownload(blob, "base64decoded.png");
  });
}

async function copyImageToClipboard() {
  try {
    const canvas = document.createElement("canvas");
    const ctx = canvas.getContext("2d");

    if (!ctx) {
      return;
    }

    const img = await useImage(url.value);

    ctx.canvas.width = img.width;
    ctx.canvas.height = img.height;
    ctx.drawImage(img, 0, 0);

    canvas.toBlob(async (blob) => {
      if (!blob) {
        console.error("Error converting image to Blob");
        return;
      }

      await navigator.clipboard.write([
        new ClipboardItem({ "image/png": blob }),
      ]);

      imageCopied.value = true;
      setTimeout(() => {
        imageCopied.value = false;
      }, 2000);
    });
  } catch (err) {
    console.error("Failed to copy image to clipboard:", err);
  }
}

const { ctrl_c } = useMagicKeys();

watch(ctrl_c, (value) => {
  if (value && !btnDisabled.value && !imageCopied.value) {
    copyImageToClipboard();
  }
});

const inputStyle = useInputStyle();
</script>
