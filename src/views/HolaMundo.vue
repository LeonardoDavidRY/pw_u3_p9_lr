<template>
  <h2>Hola mundo</h2>
  <h1>Consultando los datos de estudiante</h1>
  <button @click="mostrarId()">Mostrar ID</button>
  <p>ID Estudiante: {{ idEstudiante }}</p>
</template>

<script>
export default {
  data() {
    return {
      idEstudiante: null,
    };
  },
  
  created() {
    console.log(this.$route);
    this.idEstudiante = this.$route.params.id;
    console.log(this.$route.query.anio);
    console.log(this.$route.query.mes);
    console.log(this.$route.query.apellido);
    
  },

  methods: {
    mostrarId() {
      this.idEstudiante = this.$route.params.id;
    },
  },
};
</script>

<style>
</style>