<script>
  import ExperienceForm from "./ExperienceForm.svelte";


  // TODO 1: Déclarer 'name' et 'job' comme état réactif ($state)
  let name = 
  let job = 

  // TODO 2: Déclarer le tableau 'experiences' comme état réactif ($state)
  let experiences = [
    { id: "1", company: "Google", role: "Stagiaire", year: "2023" },
  ];

  function addExp() {
    // TODO 3: Ajouter un nouvel objet au tableau avec un id unique (crypto.randomUUID())
    // Astuce Svelte 5 : Utilisez simplement .push()
  }

  function removeExp(id) {
    // TODO 4: Filtrer le tableau pour supprimer l'élément par son id
  }
</script>

<main>
    <section class="editor">
        <h2>Éditeur de CV</h2>

        <div class="field">
            <label for="full-name">Nom Complet</label>
            <input id="full-name" type="text" />
        </div>

        <div class="field">
            <label for="job-title">Poste visé</label>
            <input id="job-title" type="text" />
        </div>

        <h3>Expériences</h3>

        {#each experiences as _, i (experiences[i].id)}
            <ExperienceForm />
        {/each}

        <button class="btn-add">+ Ajouter</button>
    </section>

    <section class="preview">
        <div class="cv-paper">
            <header>
                <h1>{name || "Votre Nom"}</h1>
                <p class="subtitle">{job || "Votre Poste"}</p>
            </header>

            <div class="content">
                <h3>Parcours professionnel</h3>
                {#each experiences as exp (exp.id)}
                    <div class="item">
                        <strong>{exp.year || "Année"}</strong> —
                        {exp.role || "Poste"} chez
                        <em>{exp.company || "Entreprise"}</em>
                    </div>
                {:else}
                    <p>Aucune expérience listée.</p>
                {/each}
            </div>
        </div>
    </section>
</main>

<style>
    /* Le CSS peut rester tel quel pour l'élève */
    main {
        display: grid;
        grid-template-columns: 1fr 1fr;
        height: 100vh;
    }
    .editor {
        background: white;
        padding: 40px;
        border-right: 1px solid #e0e0e0;
        overflow-y: auto;
    }
    .preview {
        background: #f0f2f5;
        padding: 40px;
        display: flex;
        justify-content: center;
        overflow-y: auto;
    }
    .cv-paper {
        width: 210mm;
        min-height: 297mm;
        background: white;
        padding: 50px;
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
    }
    .field {
        margin-bottom: 15px;
    }
    label {
        display: block;
        font-weight: bold;
        margin-bottom: 5px;
    }
    input {
        width: 100%;
        padding: 10px;
        border: 1px solid #ccc;
        border-radius: 4px;
    }
    .btn-add {
        width: 100%;
        background: #4a90e2;
        color: white;
        border: none;
        padding: 12px;
        border-radius: 4px;
        cursor: pointer;
        font-weight: bold;
    }
    .item {
        margin-bottom: 15px;
        border-left: 3px solid #4a90e2;
        padding-left: 10px;
    }
</style>
