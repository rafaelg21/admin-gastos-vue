<template>
    <div class="alerta">
        <slot></slot>
    </div>
</template>


<style scoped>

    .alerta {
        padding: 1rem;
        font-weight: 900;
        text-transform: uppercase;
        font-size: 1.6rem;
        text-align: center;
        background-color: #fdf3f3;
        border: 1px solid #B91C1C;
        border-radius: 1rem;
        /* border-left: .5rem solid #B91C1C; */
        color: #B91C1C;

    }

</style>