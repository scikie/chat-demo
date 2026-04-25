<script>
    // 导入一个linkify函数，你可以自己实现或使用第三方库
    // 这里假设你有一个linkify函数可以转换文本中的URL为链接
    // import { linkify } from './linkify'; // 假设的路径，需要根据实际情况调整

    export let message;

    // 使用Svelte的onMount生命周期函数来处理任何必要的初始化
    // 如果你不需要在组件挂载时执行任何操作，可以省略这部分
    // $: onMount(() => {
    //     // 在这里执行任何挂载时需要执行的代码
    // });
</script>

<div class="message" id={`m${message.id}`}>
    {#if message.body}
        <!-- 使用Svelte的插值表达式和三元运算符来处理文本 -->
        <!-- 假设linkify函数返回的是一个HTML字符串 -->
        <!-- {@html linkify(message.body)} -->
        {@html message.body}
    {:else}
        <!-- 如果没有消息内容，可以显示一个占位符 -->
        <p>No message content</p>
    {/if}
</div>

<style>
    #message {
        padding-top: 0.25em;
    }
</style>