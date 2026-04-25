<script>
    import { onMount } from "svelte";
    import Message from "./Message.svelte"; // 假设这是另一个Svelte组件，用于显示单个消息
    // import { getMessages, postMessage } from "./api"; // 假设这是与后端通信的API函数

    // 你可以在这里引入你的JavaScript文件，例如：
    // import "./chat.js";

    export let messages = [];// 里面每个元素类似 {"id":"fefac..","body":"hello svelte!"}
    $: console.log("messages: ", messages);
    let newMessage = ""; // 输入框的值
    // $: console.log("newMessage: ", newMessage);
    let submitable = true; //是否可以点击提交按钮
    let cursor = null;// 接收到的信息标头

    async function getMessage() {
        console.log("run getMessage ...");
        const args = { cursor, _xsrf: getCookie("_xsrf") };
        // console.log("getMessage args:",args);
        const body = new URLSearchParams(args).toString();
        // console.log("getMessage body:",body);
        try {
            const response = await fetch(
                "http://localhost:8888/a/message/updates",
                {
                    method: "POST",
                    headers: {
                        "Content-Type": "application/x-www-form-urlencoded",
                    },
                    body: body,
                },
            );

            // 检查响应状态
            if (!response.ok) {
                // 如果响应状态不是 2xx，抛出错误
                const errorText = await response.text();
                throw new Error(
                    `Server error: ${response.status} -${errorText}`,
                );
            }

            // 尝试解析 JSON
            const data = await response.json();
            // 处理返回的数据
            console.log("getMessage return:", data);
            if (data.messages) {
                const respMessages = data.messages;
                cursor = respMessages[respMessages.length - 1].id;
                console.log(messages.length, "new messages, cursor:", cursor);
                messages = [...messages, ...respMessages];
            }
        } catch (error) {
            console.error("Error getting message:", error);
            // 这里处理错误，例如显示错误信息给用户
        }
    }

    let errorSleepTime = 1000;
    async function poll() {
        console.log("run poll ...");
        console.log("poll cursor", cursor);
        const args = { cursor, _xsrf: getCookie("_xsrf") };
        const body = new URLSearchParams(args).toString();
        try {
            const response = await fetch(
                "http://localhost:8888/a/message/updates",
                {
                    method: "POST",
                    headers: {
                        "Content-Type": "application/x-www-form-urlencoded",
                    },
                    body: body,
                },
            );

            // 检查响应状态
            if (!response.ok) {
                // 如果响应状态不是 2xx，抛出错误
                const errorText = await response.text();
                throw new Error(
                    `Server error: ${response.status} -${errorText}`,
                );
            }

            // 尝试解析 JSON
            const data = await response.json();
            // 处理返回的数据
            console.log("poll return:", data);
            try {
                // updater.newMessages(eval("(" + response + ")"));
                if (data.messages) {
                    const respMessages = data.messages;
                    cursor = respMessages[respMessages.length - 1].id;
                    console.log(
                        messages.length,
                        "new messages, cursor:",
                        cursor,
                    );
                    messages = [...messages, ...respMessages];
                    errorSleepTime = 1000;
                    window.setTimeout(poll, errorSleepTime);
                }
            } catch (e) {
                errorSleepTime *= 2;
                console.log("Poll error; sleeping for", errorSleepTime, "ms");
                window.setTimeout(poll, errorSleepTime);
                return;
            }
        } catch (error) {
            console.error("Error getting message:", error);
            // 这里处理错误，例如显示错误信息给用户
        }
    }

    onMount(async () => {
        // 组件挂载时获取消息
        getMessage().then(poll);
    });

    function getCookie(name) {
        var r = document.cookie.match("\\b" + name + "=([^;]*)\\b");
        return r ? r[1] : undefined;
    }
    async function sendMessage() {
        console.log("run sendMessage ...");
        submitable = false;
        const message = { body: newMessage, _xsrf: getCookie("_xsrf") };
        const body = new URLSearchParams(message).toString();
        try {
            const response = await fetch(
                "http://localhost:8888/a/message/new",
                {
                    method: "POST",
                    headers: {
                        "Content-Type": "application/x-www-form-urlencoded",
                    },
                    body: body,
                },
            );

            // 检查响应状态
            if (!response.ok) {
                // 如果响应状态不是 2xx，抛出错误
                const errorText = await response.text();
                throw new Error(
                    `Server error: ${response.status} -${errorText}`,
                );
            }

            // 尝试解析 JSON
            const data = await response.json();
            // 处理返回的数据

            // console.log("/a/message/new return:", data);
            newMessage = ""; // 清空输入框

            // await poll(); // 获取新的消息
        } catch (error) {
            console.error("Error sending message:", error);
            // 这里处理错误，例如显示错误信息给用户
        }
        submitable = true;
    }

    //     // 按下回车键的处理函数
    //   function handleKeyDown(event) {
    //     if (event.key === 'Enter') {
    //       console.log('按下了回车键，输入的信息是：', newMessage);
    //       // 这里可以调用提交表单的函数，或者执行其他逻辑
    //       sendMessage();
    //     }
    //   }
</script>
<svelte:head>
    <title>svelt chat demo</title>
</svelte:head>
<div id="body">
    <div id="inbox">
        {#each messages as message (message.id)}
            <Message {message} />
        {:else}
            <li>Nothing on here!</li>
        {/each}
    </div>
    <div id="input">
        <!-- on:keydown={handleKeyDown} -->
        <form on:submit|preventDefault={sendMessage}>
            <table>
                <tr>
                    <td
                        ><input
                            type="text"
                            bind:value={newMessage}
                            style="width:500px"
                        /></td
                    >
                    <td style="padding-left:5px">
                        <input
                            type="submit"
                            value="Post"
                            disabled={!submitable}
                        />
                    </td>
                </tr>
            </table>
        </form>
    </div>
</div>

<style>
    input {
        font-family: sans-serif;
        font-size: 10pt;
        color: black;
    }

    table {
        border-collapse: collapse;
        border: 0;
    }

    td {
        border: 0;
        padding: 0;
    }

    #body {
        position: absolute;
        bottom: 10px;
        left: 10px;
    }

    #input {
        margin-top: 0.5em;
    }
    /* 其他样式 */
</style>
