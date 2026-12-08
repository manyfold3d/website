---
title: Plugins & Extras
layout: page
nav_order: 5
---

## Tools

Tools made by Manyfold users to help with their workflows:

<table>
	<tr>
		<th>Name</th>
		<th>Summary</th>
	</tr>
	<tr>
	  <td><a href="https://github.com/DarkCeltic/Browser_uploader">Browser Uploader</a><br><small>by DarkCeltic</small></td>
		<td>A browser extension for Chrome and Firefox that sends 3D models from supported model sites straight to your own Manyfold server.</td>
	</tr>
</table>

## Plugins

Plugins are optional extensions which add additional functionality to your Manyfold instance. Plugins can add elements to the user interface, add additional file types or API connections, and a lot more!

For information on how to configure your instance to run plugins, see the [admin guide](/sysadmin/plugins), and to write your own, check out the [developer guide](/technology/plugins).

<table>
	<tr>
		<th>Name</th>
		<th>Summary</th>
		<th>Version</th>
		<th style="min-width: 3rem"></th>
	</tr>
	{% for plugin in site.data.plugins %}
		<tr id="{{ plugin[0] }}">
			<td>
				<a href="{{ plugin[1].download_link }}" download>
					{{ plugin[1].name }}
				</a><br>
				<small>by <em>{{ plugin[1].creator }}</em></small>
			</td>
			<td>{{ plugin[1].summary }}</td>
			<td>
			  {{ plugin[1].version }}<br>
				<small><em>{{ plugin[1].release_date | date: "%Y-%m-%d" }}</em></small>
			</td>
			<td style="min-width: 0">
				<a href="{{ plugin[1].download_link }}" title="Download" download>
					<img src="/images/cloud-download.svg" role="presentation">
				</a>
				<br>
				<a href="{{ plugin[1].source_link }}" title="Source code">
					<img src="/images/file-earmark-code.svg" role="presentation">
				</a>
			</td>
		</tr>
	{% endfor %}
</table>
{:.note}
Plugins are a very new feature! We hope to see many more plugins soon! Why not try [writing your own](/technology/plugins)? Or, you might find more using the [manyfold-plugin](https://github.com/topics/manyfold-plugin) topic on GitHub!
