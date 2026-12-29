<div align="center">
  <img src="./orbit.gif" width="260" alt="A floating astronaut holding a ringed planet, with a black hole reflected in the visor" />
  <h3>Hi, I’m Denis Artemev</h3>
  <p>Go backend developer focused on reliable APIs, PostgreSQL and concurrency.<br />Open to Go backend developer roles.</p>
  <a href="https://t.me/redukeee"><img src="https://img.shields.io/badge/Telegram-@redukeee-EFB9F0?style=flat-square&logo=telegram&logoColor=EFB9F0&labelColor=21143C" width="151" height="20" alt="Telegram @redukeee" /></a>
  <a href="./Denis_Artemev_Go_Backend_Resume.pdf"><img src="./resume-flat.svg" width="151" height="20" alt="Resume · PDF (RU)" /></a>
</div>

<p align="center">
  <img height="40" src="https://skillicons.dev/icons?i=go" alt="Go" title="Go" />
  &nbsp;&nbsp;
  <img height="40" src="https://skillicons.dev/icons?i=postgres" alt="PostgreSQL" title="PostgreSQL" />
  &nbsp;&nbsp;
  <img height="40" src="https://skillicons.dev/icons?i=redis" alt="Redis" title="Redis" />
  &nbsp;&nbsp;
  <img height="40" src="https://skillicons.dev/icons?i=kafka" alt="Apache Kafka" title="Apache Kafka" />
  &nbsp;&nbsp;
  <img height="40" src="https://skillicons.dev/icons?i=py" alt="Python" title="Python" />
  &nbsp;&nbsp;
  <img height="40" src="https://skillicons.dev/icons?i=docker" alt="Docker" title="Docker" />
</p>

<p align="center">
  <img height="40" src="https://skillicons.dev/icons?i=linux" alt="Linux" title="Linux" />
  &nbsp;&nbsp;
  <img height="40" src="https://skillicons.dev/icons?i=arch" alt="Arch Linux" title="Arch Linux" />
  &nbsp;&nbsp;
  <img height="40" src="https://skillicons.dev/icons?i=bash" alt="Bash" title="Bash" />
  &nbsp;&nbsp;
  <img height="40" src="https://skillicons.dev/icons?i=git" alt="Git" title="Git" />
  &nbsp;&nbsp;
  <img height="40" src="https://skillicons.dev/icons?i=githubactions" alt="GitHub Actions" title="GitHub Actions" />
</p>

<div align="center">
  <h2>Selected projects</h2>
</div>

<table>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/redukeee-hse/trip-service">Trip Service</a> — Go Backend</h3>
      <p>HTTP &amp; gRPC service for managing trips, tracking driver coordinates and processing events via Kafka.</p>
      <ul>
        <li><strong>Consistency &amp; concurrency:</strong> idempotent creation via <code>Idempotency-Key</code>, partial unique index for active driver trips, and transactional <code>SELECT ... FOR UPDATE</code> completion.</li>
        <li><strong>Background pipeline &amp; messaging:</strong> ticker scanner → bounded deduplicated queue → fixed worker pool with graceful shutdown (<code>-race</code>, <code>goleak</code>), gRPC Push Service client, and Kafka Producer/Consumer with DLQ.</li>
        <li><strong>Architecture &amp; observability:</strong> layered layout enforced by <code>depguard</code>, OpenAPI &amp; Protobuf codegen, PostgreSQL integration tests via <code>testcontainers-go</code>, structured <code>slog</code> + OpenTelemetry traces and metrics.</li>
      </ul>
      <p><code>Go</code> <code>gRPC</code> <code>Kafka</code> <code>Chi</code> <code>PostgreSQL</code> <code>OpenAPI</code> <code>OpenTelemetry</code> <code>Testcontainers</code></p>
      <a href="https://github.com/redukeee-hse/trip-service#%D1%80%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D1%8F">Architecture &amp; decisions</a> · <a href="https://github.com/redukeee-hse/trip-service/pull/4">gRPC &amp; Kafka (PR #4)</a>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/redukeee-hse/control">Control</a></h3>
      <p>Local-first time tracker for Windows that records foreground apps and individual sites in Comet without leaving the PC. I defined the product and tested it in daily use; AI tools designed the UI and wrote the code.</p>
      <p><code>Electron</code> <code>JavaScript</code> <code>Windows API</code> <code>C#</code></p>
      <a href="https://github.com/redukeee-hse/control#explore-a-day">Screenshots</a> · <a href="https://github.com/redukeee-hse/control#try-it">Try the demo</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/redukeee-hse/gorkycode2025">GorkyCode</a></h3>
      <p>A walking guide to Nizhny Novgorod. A local language model suggests routes based on interests, starting point and available time.</p>
      <code>Python</code> <code>Qwen</code>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/redukeee-hse/arch-config">Arch Linux + Hyprland</a></h3>
      <p>My Arch Linux desktop setup, migrated from <a href="https://github.com/redukeee-hse/nixos-config">NixOS</a>: Hyprland in Lua, Quickshell hub, dynamic wallpaper colors and install/update scripts.</p>
      <code>Arch Linux</code> <code>Hyprland</code> <code>Lua</code> <code>Bash</code>
    </td>
  </tr>
</table>
