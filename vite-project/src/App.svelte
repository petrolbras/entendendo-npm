<script>
  import unique from 'uniq'
  import moment from 'moment';

  let data = [1, 2, 3, 3, 5, 6, 7, 8]

  console.log(unique(data))

  let myDate = new Date()
  let myCoolDate = moment(myDate).format('LL'); 
 

  console.log(myCoolDate)
  let mensagem = "Funcionou! 🚀";
</script>

<main>
  <h1>{mensagem}</h1>
  <p>Se você está vendo isso, seu App.svelte foi atualizado corretamente.</p>
</main>