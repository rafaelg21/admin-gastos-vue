<script setup>
import { ref, computed } from 'vue';
import cerrarModal from '@/assets/img/cerrar.svg';
import Alerta from './Alerta.vue';

const error = ref('');

const emit = defineEmits(['ocultar-modal', 'guardar-gasto', 'eliminar-gasto', 'update:nombre', 'update:cantidad', 'update:categoria']);
const props = defineProps({
    modal: {
        type: Object,
        required: true
    },
    nombre: {
        type: String,
        required: true
    },
    cantidad: {
        type: [String, Number],
        required: true
    },
    categoria: {
        type: String,
        required: true
    },
    disponible: {
        type: Number,
        required: true
    },
    id: {
        type: [String, null],
        required: true
    }
});


    const old = props.cantidad;


    const agregarGasto = () => {
        // validar que no haya campos vacios
        const { nombre, cantidad, categoria, disponible, id } = props;
        if([nombre, cantidad, categoria].includes('')) {
          // mostrar mensaje de error
          error.value = 'Todos los campos son obligatorios';
          setTimeout(() => {
              error.value = '';
          }, 3000);
          return;
        }
        // validar cantidad > 0
        if(cantidad <= 0) {
          error.value = 'La cantidad debe ser mayor a 0';
          setTimeout(() => {
              error.value = '';
          }, 3000);
          return;
        }

        if(id){
            if(cantidad > old + disponible) {
                error.value = 'No hay suficiente presupuesto disponible';
                setTimeout(() => {
                    error.value = '';
                }, 3000);
                return;
            }
        }else{
            if(cantidad > disponible) {
                error.value = 'No hay suficiente presupuesto disponible';
                setTimeout(() => {
                    error.value = '';
                }, 3000);
                return;
            }
        }

        
        // si todo es valido, agregar gasto
        error.value = '';
       emit('guardar-gasto');
    }


    const isEditing = computed(() => {
        return props.id
    });

</script>
<template>
    <div class="modal">
        <div class="cerrar-modal">
            <img :src="cerrarModal" alt="Cerrar Modal" 
                 @click="$emit('ocultar-modal')" 
            />
        </div>

        <div class="contenedor contenedor-formulario"
             :class="[modal.animar ? 'animar' : 'cerrar']">
            <form   class="nuevo-gasto" 
                    @submit.prevent="agregarGasto"
            >
                 <legend>{{ isEditing ? 'Editar Gasto' : 'Añadir Gasto' }}</legend>

                <Alerta v-if="error">
                        {{ error }}
                </Alerta>

                 <div class="campo">
                    <label for="nombre">Nombre Gasto:</label>
                    <input  type="text" 
                            id="nombre" 
                            placeholder="Añade el nombre del gasto" 
                            :value="nombre"
                            @input="$emit('update:nombre', $event.target.value)"
                    />
                 </div>

                 <div class="campo">
                    <label for="cantidad">Cantidad:</label>
                    <input  type="number" 
                            id="cantidad" 
                            placeholder="Añade la cantidad del gasto, ej. 300" 
                            :value="cantidad"
                            @input="$emit('update:cantidad', +$event.target.value)"
                    />
                 </div>

                 <div class="campo">
                    <label for="categoria">Categoria:</label>
                     <select id="categoria"
                             :value="categoria"
                             @change="$emit('update:categoria', $event.target.value)"
                     >
                        <option value="">-- Seleccione --</option>
                        <option value="ahorro">Ahorro</option>
                        <option value="comida">Comida</option>
                        <option value="casa">Casa</option>
                        <option value="gastos">Gastos Varios</option>
                        <option value="ocio">Ocio</option>
                        <option value="salud">Salud</option>
                        <option value="suscripciones">Suscripciones</option>
                    </select>
                 </div>

                 <input type="submit" :value="isEditing ? 'Guardar Cambios' : 'Añadir Gasto'" />
            </form>

            <button v-if="isEditing" type="button" class="btn-eliminar" 
                    @click="$emit('eliminar-gasto')"
            >
                Eliminar
            </button>
        </div>

           
    </div>
</template>
<style lang="scss" scoped>

.modal {
    position:absolute;
    background-color: rgba(0,0,0,0.9);
    top:0;
    left:0;
    right:0;
    bottom:0;
    display:flex;
   flex-direction:column;
   justify-content: center;
   align-items: center;
}

.cerrar-modal {
    position: absolute;
    top: 3rem;
    right: 3rem;    
}  

.contenedor-formulario {
    transition: all;
    transition-duration: 300ms;
    transition-timing-function: ease-in;
    opacity: 0;
}

.contenedor-formulario.animar{
    opacity: 1;
}

.contenedor-formulario.cerrar{
    opacity: 0;
}


.cerrar-modal img {
    width: 3rem;
    cursor: pointer;
}   

.nuevo-gasto {   
    display:grid;
    gap:2rem;
}

.nuevo-gasto legend {
    font-size: 3rem;
    text-align: center;
    font-weight: 700;
    color: var(--blanco);
}

.campo {
    display:grid;
    gap: 2rem;
}
.nuevo-gasto input, 
.nuevo-gasto select {
   background-color: var(--gris-claro);
   border-radius: 1rem;
   padding: 1rem;
   border: none;
   font-size:2.2rem;
}

.nuevo-gasto label {
    color: var(--blanco);
    font-size: 3rem;
}

.nuevo-gasto input[type="submit"] {
    background-color: var(--azul);
    color: var(--blanco);
    font-weight: 700;
    cursor: pointer;
}


.btn-eliminar {
    border:none;
    padding: 1rem;
    width: 100%;
    background-color: #ef4444;
    color: var(--blanco);
    font-weight: 700;
    font-size: 1.2rem;
    margin-top: 10rem;
    cursor: pointer;
}


</style>