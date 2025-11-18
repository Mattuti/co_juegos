<script setup>
import {ref} from 'vue'
var VideoJuegos = ref({
  Nombre: "",
  Plataforma: "",
  Estado:"",
  Puntuaje: "",
})

var filtrado ref({
  nombre:"",
  Plataforma: "",
  Estado:"",
  Puntuaje: "",
})

var VideoJuegos = ref([]);
var todos = ref([]);
var seleccionado = ref ([])

function agregar(){
  VideoJuegos.value.push({
    nombre: VideoJuegos.value.Nombre,
    plataforma: VideoJuegos.value.Plataforma,
    estado: VideoJuegos.value.Estado,
    Puntuaje: VideoJuegos.value.Puntuaje
  })
  VideoJuegos.value = {
    Nombre: "",
    plataforma: "",
    Estado: "",
    Puntuaje: ""
  }
  todos.value = VideoJuegos.value
}

function masinfo(idx){
  seleccionado.value = VideoJuegos.value[idk];
}
function eliminar(idx){
  VideoJuegos.value.splice(idk, 1)
}

<div class="tabla">
<table>
  <tr>
    <th>Nombre</th>
    <th>Plataforma</th>
    <th>Estado</th>
    <th>Puntaje</th>
    <th>Mas info</th>
  </tr>
  <tr v-for="(juego, idx) in jtodos": key="idx">
    <td>{{ juego.nombre }}</td>
    <td>{{ jueo.plataforma }}</td>
    <td>{{ juego.estado }}</td>
    <td>{{ juego.puntaje }}</td>
    <div class="botonestabla">
      <td><input type="button" id="bmasinfo" value="+" @click="masinfo(idx)"></td>
      <td><input type="button" id="beliminar" value="x" @click="eliminarjuego(idx)"></td>   
    </div>
  </tr>
</table>
</div>
<div id="masinfo" v-if="seleccionado">
  <h2>Información del juego</h2>
  <p>Nombre: {{ juegoseleccionado.nombre }}</p>
  <p>Plataforma: {{ juegoseleccionado.plataforma }}</p>
  <p>Estado: {{ juegoseleccionado.estado }}</p>
  <p>Puntaje: {{ juegoseleccionado.puntaje }}</p>
  <input type="button" id="bmenosinfo" value="Menos Info" @click="juegoseleccionado = null">
</div>



</script>

</form>
  <div class="filtro">
    <h1>Filtrado de datos</h1>
    <form action="">
      <label for="">Nombre</label>
      <input type="text" v-model="juego.nombre"><br>
        <label for="">Plataforma</label>
      <select class="select" type="text" v-model="juego.plataforma">
        <option value=""></option>
        <option value="ps4">PS4</option>
        <option value="ps5">PS5</option>
        <option value="xbox">XBOX</option>
        <option value="pc">PC</option>
      </select>
      <br>
      <label for="">Estado</label>
        <select  class="select" type="text" v-model="juego.estado">
        <option value=""></option>
        <option value="pendiente">Pendiente</option>
        <option value="jugando">Jugando</option>
        <option value="completado">Completado</option>
      </select>
      <br>
      <input type="button" value="Buscar" id="bjuego" @click="filtrar()">
    </form>
  </div>
<br>
<table>
  <tr>
    <th>Nombre</th>
    <th>Platarforma</th>
    <th>Estado</th>
    <th>Puntuaje</th>
    <th>Más info.</th>
  </tr>
  <tr v-for="(j, idx) in todos" :key="idx">
    <td>{{ j.Nombre }}</td>
    <td>{{ j.Plataforma }}</td>
    <td>{{ j.Estado }}</td>
    <td>j.Puntuaje</td>
  </tr>
  <div class="Botones">
    <td><input type="button" id="bmasinfo" value="+" @click="masinfo(idx)"></td>
    <id><input type="button" id="beliminar" value="x" @click="eliminar"></id>
  </div>
</table>
<h3>Videojuegos</h3>
<form>
  <label for="Nombre">Nombre</label>
</form>
<table>

</table>
<div>

</div>
</template>
