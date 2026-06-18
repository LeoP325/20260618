<template>
  <svg
    class="圖層_1"
    enable-background="new 0 0 165.771 314.765"
    height="314.765px"
    version="1.1"
    viewBox="0 0 165.771 314.765"
    width="165.771px"
    x="0px"
    xml:space="preserve"
    xmlns="http://www.w3.org/2000/svg"
    xmlns:xlink="http://www.w3.org/1999/xlink"
    y="0px"
  >
    <path
      id="g"
      :class="{ active: '0235689'.includes(data)}"
      d="M149.664,306.711c0,4.448-3.606,8.054-8.054,8.054H24.161
      c-4.448,0-8.054-3.605-8.054-8.054l0,0c0-4.448,3.606-8.054,8.054-8.054H141.61C146.058,298.657,149.664,302.263,149.664,306.711
      L149.664,306.711z"
      stroke="#231815"
      stroke-miterlimit="10"
    />

    <path
      id="f"
      :class="{ active: '013456789'.includes(data)}"
      d="M157.718,165.101c4.448,0,8.054,3.606,8.054,8.054v117.449
      c0,4.448-3.606,8.054-8.054,8.054l0,0c-4.448,0-8.054-3.605-8.054-8.054V173.154C149.664,168.707,153.27,165.101,157.718,165.101
      L157.718,165.101z"
      stroke="#231815"
      stroke-miterlimit="10"
    />

    <path
      id="e"
      :class="{ active: '0268'.includes(data)}"
      d="M8.054,165.101c4.448,0,8.054,3.606,8.054,8.054v117.449
      c0,4.448-3.606,8.054-8.054,8.054l0,0c-4.448,0-8.054-3.605-8.054-8.054V173.154C0,168.707,3.606,165.101,8.054,165.101
      L8.054,165.101z"
      stroke="#231815"
      stroke-miterlimit="10"
    />

    <path
      id="d"
      :class="{ active: '2345689'.includes(data)}"
      d="M149.664,157.378c0,4.448-3.606,8.054-8.054,8.054H24.161
      c-4.448,0-8.054-3.606-8.054-8.054l0,0c0-4.448,3.606-8.054,8.054-8.054H141.61C146.058,149.324,149.664,152.93,149.664,157.378
      L149.664,157.378z"
      stroke="#231815"
      stroke-miterlimit="10"
    />

    <path
      id="c"
      :class="{ active: '01234789'.includes(data) }"
      d="M157.718,16.107c4.448,0,8.054,3.606,8.054,8.054V141.61
      c0,4.448-3.606,8.054-8.054,8.054l0,0c-4.448,0-8.054-3.606-8.054-8.054V24.161C149.664,19.713,153.27,16.107,157.718,16.107
      L157.718,16.107z"
      stroke="#231815"
      stroke-miterlimit="10"
    />

    <path
      id="b"
      :class="{ active: '02356789'.includes(data) }"
      d="M149.664,8.054c0,4.448-3.606,8.054-8.054,8.054H24.161
      c-4.448,0-8.054-3.606-8.054-8.054l0,0C16.107,3.606,19.713,0,24.161,0H141.61C146.058,0,149.664,3.606,149.664,8.054L149.664,8.054
      z"
      stroke="#231815"
      stroke-miterlimit="10"
    />

    <path
      id="a"
      :class="{ active: '045689'.includes(data)}"
      d="M8.054,16.107c4.448,0,8.054,3.606,8.054,8.054V141.61
      c0,4.448-3.606,8.054-8.054,8.054l0,0c-4.448,0-8.054-3.606-8.054-8.054V24.161C0,19.713,3.606,16.107,8.054,16.107L8.054,16.107z"
      stroke="#231815"
      stroke-miterlimit="10"
    />

    <circle
      :class="{ active: data === ':' }"
      cx="82.886"
      cy="82.886"
      fill="#231815"
      r="10.403"
      stroke="#231815"
      stroke-miterlimit="10"
    />

    <circle
      :class="{ active: data === ':' }"
      cx="82.886"
      cy="231.879"
      fill="#231815"
      r="10.403"
      stroke="#231815"
      stroke-miterlimit="10"
    />
  </svg>
</template>

<script setup>
  // data = 顯示的數字或 :
  // color = 顯示的顏色
  defineProps(['data', 'color'])
</script>

<style scoped>
svg {
  width: 100px;
  margin: 10px;
  filter: drop-shadow(0px 0px 5px yellow);
}
path, circle {
  fill:transparent
}
.active {
  fill: v-bind(color)
}
</style>
