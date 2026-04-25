<script>
  // import Todos from "./components/Todos.svelte";
  import Chat from "./components/Chat.svelte";
  let messages = [
    { id: 1, body: "Create a Svelte starter app" },
    { id: 2, body: "Create your first component" },
    { id: 3, body: "Complete the rest of the tutorial" }
  ];
</script>

<Chat {messages}/>
