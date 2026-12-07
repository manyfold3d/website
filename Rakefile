require "dotenv"
Dotenv.load

require "octokit"
require "yaml"

task default: :download_release_notes

desc "Downloads latest release notes and creates news posts"
task :download_release_notes do
  releases = client.releases("manyfold3d/manyfold")
  create_latest_release_file(releases.first)
  releases.each do |release|
    create_release_notes_file(release)
  end
end

desc "Finds tagged plugins and updates list"
task :sync_plugin_list do
  repos = client.search_repos("topic:manyfold-plugin")
  plugins = repos[:items].map do |repo|
    release = client.releases(repo.full_name).first
    [
      repo.full_name.tr("/","-"),
      {
        "name" => repo.name,
        "creator" => repo.owner.login,
        "summary" => repo.description,
        "source_link" => repo.html_url,
        "version" => release&.name,
        "download_link" => release&.zipball_url || "#{repo.html_url}/archive/refs/heads/#{repo.default_branch}.zip",
        "release_date" => release&.published_at,
      }.compact
    ]
  end.to_h
  File.open("_data/plugins.yml", "w") { |f| f.write plugins.sort_by{ it[1]["name"] }.to_yaml }
end

def client
  Octokit::Client.new(access_token: ENV.fetch("GITHUB_ACCESS_TOKEN"))
end

def create_latest_release_file(release)
  File.open("_data/releases.yml", "w") do |f|
    f.puts <<~EOF
      ---
      latest:
        name: #{release.name}
        path: #{permalink(release)}
    EOF
  end
end

def create_release_notes_file(release)
  File.open("_posts/#{filename(release)}.md", "w") do |f|
    f.puts <<~EOF
      ---
      title: Release #{release.name}
      date: #{release.published_at}
      category: releases
      ---
      #{fix_links release.body}

      See the original release on GitHub: [#{release.name}](#{release.html_url})
    EOF
  end
end

def filename(release)
  [
    release.published_at.strftime("%F"),
    "release",
    release.name.tr(".", "-")
  ].join("-")
end

def permalink(release)
  [
    "",
    "news",
    release.published_at.strftime("%Y/%m/%d"),
    "release-#{release.name.tr(".", "-")}.html"
  ].join("/")
end

def fix_links(markdown)
  markdown.gsub!(/https:\/\/github.com\/([\w\/]+)\/pull\/([0-9]+)/, "[#\\2](https://github.com/\\1/pull/\\2)")
  markdown.gsub!(/(\s)@(\w+)(\s)/, "\\1[@\\2](https://github.com/\\2)\\3")
  markdown.gsub!(/https:\/\/github.com\/([\w\/]+)\/compare\/([\w.]+)/, "[\\2](https://github.com/\\1/compare/\\2)")
  markdown
end
