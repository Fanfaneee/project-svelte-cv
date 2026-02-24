<script>
    // TODO 10: Récupérer les props 'exp' (bindable) et 'onRemove' via $props()
    let {} = $props();

    function handleRemove() {
        // TODO 11: Appeler la fonction 'onRemove' avec l'ID de l'expérience
    }
</script>

<div class="exp-card">
    <div class="field">
        <label for="company-{exp.id}">Entreprise</label>
        <input
            id="company-{exp.id}"
            placeholder="Ex: Google"
            bind:value={exp.company}
        />
    </div>

    <div class="field">
        <label for="role-{exp.id}">Poste</label>
        <input
            id="role-{exp.id}"
            placeholder="Ex: Développeur"
            bind:value={exp.role}
        />
    </div>

    <div class="field">
        <label for="year-{exp.id}">Année</label>
        <input
            id="year-{exp.id}"
            placeholder="Ex: 2023"
            bind:value={exp.year}
        />
    </div>

    <button type="button" class="btn-delete"> Retirer </button>
</div>

<style>
    .exp-card {
        border: 1px solid #e0e0e0;
        padding: 15px;
        margin-bottom: 15px;
        border-radius: 8px;
        background: #fafafa;
    }
    .field {
        margin-bottom: 10px;
    }
    label {
        display: block;
        font-weight: bold;
        font-size: 0.8rem;
        margin-bottom: 4px;
    }
    input {
        width: 100%;
        padding: 8px;
        border: 1px solid #ccc;
        border-radius: 4px;
    }
    .btn-delete {
        background: #ff4d4d;
        color: white;
        border: none;
        padding: 5px 10px;
        border-radius: 4px;
        cursor: pointer;
    }
</style>
