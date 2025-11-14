<script lang="ts">
  import { onMount } from 'svelte';
  import { initHaexHub, haexHub, context } from '@haex-space/sdk/svelte';
  import manifest from '../haextension/manifest.json';

  let status = '';
  let tables: string[] = [];
  let testData: Array<Record<string, unknown>> = [];
  let isError = false;

  onMount(() => {
    initHaexHub({ manifest });
  });

  // React to context changes
  $: if ($context) {
    console.log('[haex-demo-svelte] Context changed:', $context);

    // Here you would typically update your app's theme and locale
    // Example: document.documentElement.classList.toggle('dark', $context.theme === 'dark')
  }

  async function createTable() {
    try {
      status = 'Creating test table...';
      isError = false;

      const tableName = haexHub.getTableName('test_table');

      const query = `
        CREATE TABLE IF NOT EXISTS ${tableName} (
          id TEXT PRIMARY KEY,
          name TEXT,
          created_at TEXT DEFAULT CURRENT_TIMESTAMP
        )
      `;

      await haexHub.client!.execute(query);

      status = `Test table created successfully!\nTable name: ${tableName}`;
    } catch (error) {
      console.error('Create table failed:', error);
      status = `Error: ${JSON.stringify(error, null, 2)}`;
      isError = true;
    }
  }

  async function listTables() {
    try {
      status = 'Checking test table...';
      isError = false;

      const tableName = haexHub.getTableName('test_table');

      try {
        await haexHub.client!.query(`SELECT name FROM ${tableName} LIMIT 1`);
        tables = [tableName];
        status = `Test table exists: ${tableName}`;
      } catch {
        tables = [];
        status = 'Test table does not exist yet. Create it first.';
      }
    } catch (error) {
      console.error('List tables failed:', error);
      status = `Error: ${JSON.stringify(error, null, 2)}`;
      isError = true;
    }
  }

  async function insertTestData() {
    try {
      status = 'Inserting test data...';
      isError = false;

      const tableName = haexHub.getTableName('test_table');

      await haexHub.client!.execute(`INSERT INTO ${tableName} (id, name) VALUES (?, ?)`, [
        crypto.randomUUID(),
        `Test User ${Date.now()}`,
      ]);

      status = 'Test data inserted successfully!';
    } catch (error) {
      console.error('Insert data failed:', error);
      status = `Error: ${error}`;
      isError = true;
    }
  }

  async function queryTestData() {
    try {
      status = 'Querying test data...';
      isError = false;

      const tableName = haexHub.getTableName('test_table');

      const result = await haexHub.client!.query<Record<string, unknown>>(
        `SELECT * FROM ${tableName}`
      );

      testData = result;
      status = `Found ${result.length} record(s)`;
    } catch (error) {
      console.error('Query data failed:', error);
      status = `Error: ${error}`;
      isError = true;
    }
  }
</script>

<main>
  <div class="container">
    <header>
      <h1>HaexHub SDK Demo (Svelte)</h1>
      <p class="subtitle">Database Connection Test</p>
    </header>

    <div class="button-group">
      <button class="btn btn-primary" on:click={createTable}>
        ➕ Create Test Table
      </button>
      <button class="btn btn-neutral" on:click={listTables}>
        📊 List Tables
      </button>
      <button class="btn btn-success" on:click={insertTestData}>
        ⬇️ Insert Test Data
      </button>
      <button class="btn btn-secondary" on:click={queryTestData}>
        🔍 Query Test Data
      </button>
    </div>

    {#if status}
      <div class="alert {isError ? 'alert-error' : 'alert-success'}">
        <strong>{isError ? '❌ Error' : '✅ Success'}</strong>
        <pre>{status}</pre>
      </div>
    {/if}

    {#if tables.length > 0}
      <div class="card">
        <h2>Tables</h2>
        <ul>
          {#each tables as table}
            <li><code>{table}</code></li>
          {/each}
        </ul>
      </div>
    {/if}

    {#if testData.length > 0}
      <div class="card">
        <h2>Test Data ({testData.length} records)</h2>
        <pre>{JSON.stringify(testData, null, 2)}</pre>
      </div>
    {/if}

    {#if $context}
      <div class="card">
        <h2>Application Context</h2>
        <div style="display: flex; flex-direction: column; gap: 0.75rem;">
          <div>
            <span style="font-size: 0.875rem; font-weight: 500;">Theme:</span>
            <code style="margin-left: 0.5rem;">{$context.theme}</code>
          </div>
          <div>
            <span style="font-size: 0.875rem; font-weight: 500;">Locale:</span>
            <code style="margin-left: 0.5rem;">{$context.locale}</code>
          </div>
          <div style="font-size: 0.75rem; color: #6b7280; margin-top: 0.5rem;">
            The extension automatically updates when the user changes theme or language in HaexHub.
          </div>
        </div>
      </div>
    {/if}
  </div>
</main>

<style>
  :global(body) {
    margin: 0;
    padding: 0;
  }

  main {
    min-height: 100vh;
    background: #f9fafb;
    padding: 2rem;
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
  }

  header h1 {
    font-size: 2rem;
    font-weight: bold;
    margin-bottom: 0.5rem;
    color: #111827;
  }

  .subtitle {
    color: #6b7280;
    margin: 0;
  }

  .button-group {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
  }

  .btn {
    padding: 0.75rem 1.5rem;
    font-size: 1rem;
    font-weight: 500;
    border: none;
    border-radius: 0.5rem;
    cursor: pointer;
    transition: all 0.2s;
  }

  .btn:hover {
    transform: translateY(-1px);
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  }

  .btn-primary {
    background: #ff3e00;
    color: white;
  }

  .btn-neutral {
    background: #f3f4f6;
    color: #374151;
  }

  .btn-success {
    background: #10b981;
    color: white;
  }

  .btn-secondary {
    background: #c026d3;
    color: white;
  }

  .alert {
    padding: 1rem;
    border-radius: 0.5rem;
    border: 1px solid;
  }

  .alert-success {
    background: #d1fae5;
    border-color: #10b981;
    color: #065f46;
  }

  .alert-error {
    background: #fee2e2;
    border-color: #ef4444;
    color: #991b1b;
  }

  .alert strong {
    display: block;
    margin-bottom: 0.5rem;
  }

  .alert pre {
    margin: 0;
    white-space: pre-wrap;
    font-family: monospace;
    font-size: 0.875rem;
  }

  .card {
    background: white;
    border-radius: 0.5rem;
    padding: 1.5rem;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  }

  .card h2 {
    font-size: 1.125rem;
    font-weight: 600;
    margin-top: 0;
    margin-bottom: 1rem;
    color: #111827;
  }

  .card ul {
    list-style: none;
    padding: 0;
    margin: 0;
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  .card li {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    color: #111827;
  }

  .card code {
    font-family: monospace;
    font-size: 0.875rem;
    background: #e5e7eb;
    color: #1f2937;
    padding: 0.25rem 0.5rem;
    border-radius: 0.25rem;
  }

  .card pre {
    font-family: monospace;
    font-size: 0.875rem;
    overflow: auto;
    background: #f3f4f6;
    color: #1f2937;
    padding: 1rem;
    border-radius: 0.375rem;
    margin: 0;
  }
</style>
