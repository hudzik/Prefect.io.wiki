# Installation
<details>
<summary>error: externally-managed-environment</summary>
`sudo apt install pipx`<br>
`pipx install prefect`<br>
`prefect version`<br>
</details>

# Starting
<details>
<summary>Errors in console after successfully running a script</summary>
Your flow run finished successfully:<br>
Flow run 'shrewd-seal' - Finished in state Completed('All states completed.')<br>
The errors come after Prefect stops the temporary server:<br>
prefect - Stopping temporary server on http://XXXX:YYYY<br>
<br>
TO DO:<br>
Switch to Postgres instead of SQLite if you need persistent / production setup.<br>
Use engine.dispose() or explicit session cleanup before shutdown.<br>
</details>

<details>
<summary>Starting</summary>
pipx run prefect python gs.py
</details>
