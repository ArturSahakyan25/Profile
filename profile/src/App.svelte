<script lang="ts">
  const userpic: string =
    "https://media.licdn.com/dms/image/v2/D4E03AQHjVT1_qW1SWg/profile-displayphoto-shrink_800_800/B4EZZcUIE6HMAc-/0/1745305502587?e=1759968000&v=beta&t=UGzahsYxL7A9aj4xvvmLIK0nCFnxjabRac6thoYxQu4";
  const name: string = "Artur Sahakyan";
  const infos: string = "Angular | React | Svelte";
  const img_profile: string = "src/assets/telegram_6.svg";
</script>

<main class="vcard">
  <img src={userpic} class="foto userpic" alt="userpic" />
  <h1 class="fn">{name}</h1>
  <h3 class="nickname">Software Engineer</h3>
  <h2 class="category">
    {infos}
  </h2>

  <ul class="vcard__links">
    <li>
      <a
        href="https://github.com/ArturSahakyan25"
        target="_blank"
        rel="noopener"
        aria-label="github"
      >
        <i class="im">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="32"
            height="32"
            viewBox="0 0 32 32"
            ><path
              d="M16,2.345c7.735,0,14,6.265,14,14-.002,6.015-3.839,11.359-9.537,13.282-.7,.14-.963-.298-.963-.665,0-.473,.018-1.978,.018-3.85,0-1.312-.437-2.152-.945-2.59,3.115-.35,6.388-1.54,6.388-6.912,0-1.54-.543-2.783-1.435-3.762,.14-.35,.63-1.785-.14-3.71,0,0-1.173-.385-3.85,1.435-1.12-.315-2.31-.472-3.5-.472s-2.38,.157-3.5,.472c-2.677-1.802-3.85-1.435-3.85-1.435-.77,1.925-.28,3.36-.14,3.71-.892,.98-1.435,2.24-1.435,3.762,0,5.355,3.255,6.563,6.37,6.913-.403,.35-.77,.963-.893,1.872-.805,.368-2.818,.963-4.077-1.155-.263-.42-1.05-1.452-2.152-1.435-1.173,.018-.472,.665,.017,.927,.595,.332,1.277,1.575,1.435,1.978,.28,.787,1.19,2.293,4.707,1.645,0,1.173,.018,2.275,.018,2.607,0,.368-.263,.787-.963,.665-5.719-1.904-9.576-7.255-9.573-13.283,0-7.735,6.265-14,14-14Z"
            ></path></svg
          ></i
        ></a
      >
    </li>
    <li>
      <a
        href="https://www.linkedin.com/in/artur-sahakyan-415b20251/"
        target="_blank"
        rel="noopener"
        aria-label="LinkedIn"
        ><i class="im"
          ><svg
            enable-background="new 0 0 32 32"
            version="1.1"
            viewBox="0 0 32 32"
            xml:space="preserve"
            xmlns="http://www.w3.org/2000/svg"
            xmlns:xlink="http://www.w3.org/1999/xlink"
            ><path
              d="M26.111,3H5.889c-1.595,0-2.889,1.293-2.889,2.889V26.111c0,1.595,1.293,2.889,2.889,2.889H26.111c1.595,0,2.889-1.293,2.889-2.889V5.889c0-1.595-1.293-2.889-2.889-2.889ZM10.861,25.389h-3.877V12.87h3.877v12.519Zm-1.957-14.158c-1.267,0-2.293-1.034-2.293-2.31s1.026-2.31,2.293-2.31,2.292,1.034,2.292,2.31-1.026,2.31-2.292,2.31Zm16.485,14.158h-3.858v-6.571c0-1.802-.685-2.809-2.111-2.809-1.551,0-2.362,1.048-2.362,2.809v6.571h-3.718V12.87h3.718v1.686s1.118-2.069,3.775-2.069,4.556,1.621,4.556,4.975v7.926Z"
              fill-rule="evenodd"
            ></path></svg
          ></i
        ></a
      >
    </li>
    <li>
      <a
        href="https://t.me/Sahakyan_Artur"
        target="_blank"
        rel="noopener"
        aria-label="Telegram"
      >
        <i class="im">
          <svg
            enable-background="new 0 0 32 32"
            xmlns="http://www.w3.org/2000/svg"
            width="32"
            height="32"
            fill="black"
            class="bi bi-telegram"
            viewBox="0 0 16 16"
          >
            <path
              d="M16 8A8 8 0 1 1 0 8a8 8 0 0 1 16 0M8.287 5.906q-1.168.486-4.666 2.01-.567.225-.595.442c-.03.243.275.339.69.47l.175.055c.408.133.958.288 1.243.294q.39.01.868-.32 3.269-2.206 3.374-2.23c.05-.012.12-.026.166.016s.042.12.037.141c-.03.129-1.227 1.241-1.846 1.817-.193.18-.33.307-.358.336a8 8 0 0 1-.188.186c-.38.366-.664.64.015 1.088.327.216.589.393.85.571.284.194.568.387.936.629q.14.092.27.187c.331.236.63.448.997.414.214-.02.435-.22.547-.82.265-1.417.786-4.486.906-5.751a1.4 1.4 0 0 0-.013-.315.34.34 0 0 0-.114-.217.53.53 0 0 0-.31-.093c-.3.005-.763.166-2.984 1.09"
            />
          </svg>
        </i>
      </a>
    </li>
  </ul>
</main>

<style>
  .vcard {
    width: 320px;
    min-height: 400px;
    padding: 30px 40px;
    box-shadow:
      0 0 6px 0 rgba(0, 0, 0, 0.04),
      0 4px 10px 0 rgba(13, 35, 67, 0.25);
    border-radius: 5px;
    box-sizing: border-box;
  }
  .vcard .userpic {
    display: block;
    height: 250px;
    width: 250px;
    margin: 0 auto;
    border-radius: 15px;
    filter: grayscale(0.5) brightness(1);
    box-shadow:
      0 14px 28px rgba(0, 0, 0, 0.25),
      0 10px 10px rgba(0, 0, 0, 0.22);
  }
  .vcard h3 {
    margin: 0;
    font-size: 18px;
    color: #666;
  }
  .vcard h2,
  .vcard__links a:visited {
    color: gray;
  }
  .vcard h2 {
    font-weight: 100;
    font-size: 15px;
    margin: 10px 0 0;
  }
  .vcard h1,
  .vcard h2,
  .vcard h3,
  .vcard__links {
    padding: 0;
  }
  .vcard__links i {
    display: inline-block;
    width: 32px;
    height: 32px;
  }
  i {
    font-style: italic;
  }
  .vcard__links li:last-child {
    margin-right: 0;
  }
  .vcard__links li {
    display: inline;
    margin-right: 16px;
  }
  .vcard__links {
    text-align: center;
  }
  .vcard__links {
    margin-top: 24px;
    list-style-type: none;
    line-height: 1.5em;
  }
  .vcard h1 {
    font-weight: 100;
    font-size: 34px;
    margin: 30px 0 0;
  }
</style>
