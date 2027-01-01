<script>
// Durée restante du timer, en secondes (300 = 5 minutes)
let duration = $state(300);
// Minutes entières à afficher, recalculées quand duration change
let minutes = $derived(Math.floor(duration / 60))
// Secondes restantes après les minutes entières (0 à 59)
let seconds = $derived(duration % 60)

function removeTime(){ duration= Math.max(0,duration-30)}//fonction pour bloquer timer a 0.
</script>

<section>
  <h1>Countdown</h1>
  <p>Time remaining: {minutes}:{seconds}</p>
  <button onclick={() => duration += 30}>+30</button>
  <button onclick={removeTime}>-30</button>
</section>