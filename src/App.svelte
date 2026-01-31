<script>
  import { onMount } from 'svelte';
  import { fade, slide, fly } from 'svelte/transition';
  import { flip } from 'svelte/animate';

  let newTodoText = $state('');
  let todos = $state([]);
  let filter = $state('all'); // all, active, completed

  // Load from localStorage on mount
  onMount(() => {
    const saved = localStorage.getItem('premium-todos');
    if (saved) {
      todos = JSON.parse(saved);
    }
  });

  // Save to localStorage whenever todos change
  $effect(() => {
    localStorage.setItem('premium-todos', JSON.stringify(todos));
  });

  let filteredTodos = $derived(
    todos.filter(t => {
      if (filter === 'active') return !t.completed;
      if (filter === 'completed') return t.completed;
      return true;
    })
  );

  function addTodo() {
    if (!newTodoText.trim()) return;
    todos = [
      {
        id: crypto.randomUUID(),
        text: newTodoText,
        completed: false,
        createdAt: Date.now()
      },
      ...todos
    ];
    newTodoText = '';
  }

  function toggleTodo(id) {
    todos = todos.map(t => t.id === id ? { ...t, completed: !t.completed } : t);
  }

  function deleteTodo(id) {
    todos = todos.filter(t => t.id !== id);
  }

  function clearCompleted() {
    todos = todos.filter(t => !t.completed);
  }
</script>

<main class="container">
  <div class="header">
    <h1>Focus<span class="highlight">Flow</span></h1>
    <p>Get things done, in style.</p>
  </div>

  <div class="input-group">
    <input 
      type="text" 
      bind:value={newTodoText} 
      placeholder="What needs to be done?" 
      onkeydown={(e) => e.key === 'Enter' && addTodo()}
    />
    <button onclick={addTodo} aria-label="Add task">
      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="5" x2="12" y2="19"></line><line x1="5" y1="12" x2="19" y2="12"></line></svg>
    </button>
  </div>

  <div class="filters">
    <button class:active={filter === 'all'} onclick={() => filter = 'all'}>All</button>
    <button class:active={filter === 'active'} onclick={() => filter = 'active'}>Active</button>
    <button class:active={filter === 'completed'} onclick={() => filter = 'completed'}>Completed</button>
  </div>

  <div class="todo-list">
    {#if todos.length === 0}
      <div class="empty-state" in:fade>
        <p>No tasks yet. Add one above!</p>
      </div>
    {:else if filteredTodos.length === 0}
      <div class="empty-state" in:fade>
        <p>No {filter} tasks found.</p>
      </div>
    {/if}

    {#each filteredTodos as todo (todo.id)}
      <div 
        class="todo-item" 
        class:completed={todo.completed}
        animate:flip={{ duration: 300 }}
        in:fly={{ y: 20, duration: 300 }}
        out:slide={{ duration: 300 }}
      >
        <button class="checkbox" onclick={() => toggleTodo(todo.id)}>
          {#if todo.completed}
            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"></polyline></svg>
          {/if}
        </button>
        <span class="text">{todo.text}</span>
        <button class="delete-btn" onclick={() => deleteTodo(todo.id)}>
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="3 6 5 6 21 6"></polyline><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path><line x1="10" y1="11" x2="10" y2="17"></line><line x1="14" y1="11" x2="14" y2="17"></line></svg>
        </button>
      </div>
    {/each}
  </div>

  {#if todos.some(t => t.completed)}
    <div class="footer-actions" in:fade>
      <button onclick={clearCompleted} class="clear-btn">Clear Completed</button>
    </div>
  {/if}

</main>

<style>
  .container {
    width: 100%;
    max-width: 500px;
    padding: 2rem;
    background: var(--card-bg);
    backdrop-filter: blur(16px);
    -webkit-backdrop-filter: blur(16px);
    border-radius: 24px;
    border: 1px solid rgba(255, 255, 255, 0.1);
    box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
  }

  .header {
    margin-bottom: 2rem;
    text-align: center;
  }

  h1 {
    font-size: 2.5rem;
    font-weight: 700;
    margin-bottom: 0.5rem;
    background: linear-gradient(135deg, #fff 0%, #94a3b8 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    letter-spacing: -1px;
  }

  .highlight {
    background: linear-gradient(135deg, #8b5cf6 0%, #ec4899 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  .header p {
    color: var(--text-secondary);
  }

  .input-group {
    display: flex;
    gap: 0.75rem;
    margin-bottom: 2rem;
    position: relative;
  }

  input {
    flex: 1;
    background: rgba(15, 23, 42, 0.6);
    border: 1px solid rgba(255, 255, 255, 0.1);
    padding: 1rem 1.25rem;
    border-radius: 12px;
    color: white;
    font-size: 1rem;
    transition: all 0.2s;
  }

  input:focus {
    border-color: var(--accent);
    box-shadow: 0 0 0 4px var(--accent-glow);
  }

  .input-group button {
    background: var(--accent);
    color: white;
    width: 3.5rem; /* fixed width for square aspect ratio potential, or just width matching height */
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.2s;
  }

  .input-group button:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px var(--accent-glow);
  }

  .filters {
    display: flex;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    padding: 0.25rem;
    background: rgba(15, 23, 42, 0.3);
    border-radius: 12px;
  }

  .filters button {
    flex: 1;
    padding: 0.5rem;
    border-radius: 8px;
    color: var(--text-secondary);
    font-size: 0.875rem;
    font-weight: 500;
    transition: all 0.2s;
  }

  .filters button.active {
    background: rgba(255, 255, 255, 0.1);
    color: white;
  }

  .todo-list {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .todo-item {
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 1rem;
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.05);
    border-radius: 16px;
    transition: all 0.2s;
  }

  .todo-item:hover {
    background: rgba(255, 255, 255, 0.05);
    transform: translateX(4px);
  }

  .checkbox {
    width: 24px;
    height: 24px;
    border-radius: 6px;
    border: 2px solid var(--text-secondary);
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.2s;
    flex-shrink: 0;
  }

  .todo-item.completed .checkbox {
    background: var(--success);
    border-color: var(--success);
    color: #fff;
  }

  .checkbox:hover {
    border-color: var(--accent);
  }

  .text {
    flex: 1;
    font-size: 1rem;
    transition: all 0.2s;
    word-break: break-word;
  }

  .todo-item.completed .text {
    text-decoration: line-through;
    color: var(--text-secondary);
    opacity: 0.6;
  }

  .delete-btn {
    color: var(--text-secondary);
    opacity: 0;
    transition: all 0.2s;
    padding: 0.5rem;
    border-radius: 8px;
  }

  .todo-item:hover .delete-btn {
    opacity: 1;
  }

  .delete-btn:hover {
    color: var(--danger);
    background: rgba(239, 68, 68, 0.1);
  }

  .empty-state {
    text-align: center;
    padding: 2rem;
    color: var(--text-secondary);
  }

  .footer-actions {
    margin-top: 2rem;
    display: flex;
    justify-content: center;
  }

  .clear-btn {
    color: var(--text-secondary);
    font-size: 0.875rem;
    text-decoration: underline;
    opacity: 0.8;
  }
  
  .clear-btn:hover {
    color: var(--danger);
    opacity: 1;
  }
</style>
