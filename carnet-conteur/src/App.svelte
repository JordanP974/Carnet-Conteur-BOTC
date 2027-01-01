<script>
let duration = $state(300); 
let minutes = $derived(Math.floor(duration / 60))
let seconds = $derived(duration % 60)

function removeTime(){ duration= Math.max(0,duration-30)}
</script>

<section>
  <h1>Countdown</h1>
  <p>Time remaining: {minutes}:{seconds}</p>
  <button onclick={() => duration += 30}>+30</button>
  <button onclick={removeTime}>-30</button>
</section>