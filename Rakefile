# frozen_string_literal: true

require 'confidante'
require 'rake_git'
require 'rake_git_crypt'
require 'rake_github'
require 'rake_gpg'
require 'rake_infrablocks'
require 'rake_leiningen'
require 'rake_slack'
require 'rubocop/rake_task'

task default: %i[
  build:code:fix
  library:check
  library:test:unit
]

RakeLeiningen.define_installation_tasks(
  version: '2.10.0'
)

RakeGitCrypt.define_standard_tasks(
  namespace: :git_crypt,

  provision_secrets_task_name: :'secrets:provision',
  destroy_secrets_task_name: :'secrets:destroy',

  install_commit_task_name: :'git:commit',
  uninstall_commit_task_name: :'git:commit',

  gpg_user_key_paths: %w[
    config/gpg
    config/secrets/ci/gpg.public
  ]
)

namespace :git do
  RakeGit.define_commit_task(
    argument_names: [:message]
  ) do |t, args|
    t.message = args.message
  end
end

namespace :encryption do
  namespace :directory do
    desc 'Ensure CI secrets directory exists.'
    task :ensure do
      FileUtils.mkdir_p('config/secrets/ci')
    end
  end

  namespace :passphrase do
    desc 'Generate encryption passphrase for CI GPG key'
    task generate: ['directory:ensure'] do
      File.write(
        'config/secrets/ci/encryption.passphrase',
        SecureRandom.base64(36)
      )
    end
  end
end

namespace :keys do
  namespace :secrets do
    namespace :gpg do
      RakeGPG.define_generate_key_task(
        output_directory: 'config/secrets/ci',
        name_prefix: 'gpg',
        owner_name: 'LogicBlocks Maintainers',
        owner_email: 'maintainers@logicblocks.io',
        owner_comment: 'antsy CI Key'
      )
    end

    task generate: ['gpg:generate']
  end
end

namespace :secrets do
  namespace :directory do
    desc 'Ensure secrets directory exists and is set up correctly'
    task :ensure do
      FileUtils.mkdir_p('config/secrets')
      unless File.exist?('config/secrets/.unlocked')
        File.write('config/secrets/.unlocked',
                   'true')
      end
    end
  end

  desc 'Generate all generatable secrets.'
  task regenerate: %w[
    encryption:passphrase:generate
    keys:secrets:generate
  ]

  desc 'Provision all secrets.'
  task provision: [:regenerate]

  desc 'Delete all secrets.'
  task :destroy do
    rm_rf 'config/secrets'
  end

  desc 'Rotate all secrets.'
  task rotate: [:'git_crypt:reinstall']
end

# rubocop:disable Metrics/BlockLength
RakeGithub.define_repository_tasks(
  namespace: :github,
  repository: 'logicblocks/antsy'
) do |t|
  # Resolve the operator's own token once and fail fast: a missing or empty
  # one would otherwise surface later as an opaque Octokit 401.
  github_token = ENV['GITHUB_TOKEN'].to_s.strip
  if github_token.empty?
    github_token = begin
      `gh auth token`
    rescue Errno::ENOENT
      ''
    end.strip
  end
  if github_token.empty?
    raise 'No GitHub token available: set GITHUB_TOKEN or run `gh auth login`'
  end

  t.access_token = github_token

  # Guard against a locked clone: without it, github:secrets:ensure would
  # upload git-crypt ciphertext as the secret.
  passphrase_path = 'config/secrets/ci/encryption.passphrase'
  unless File.exist?(passphrase_path)
    raise "#{passphrase_path} not found: provisioning needs the " \
          'git-crypted CI passphrase; run from the repo root in an ' \
          'unlocked clone'
  end
  passphrase = File.binread(passphrase_path)
  if passphrase.start_with?("\x00GITCRYPT")
    raise 'encryption.passphrase is git-crypt ciphertext: unlock the ' \
          'clone before provisioning'
  end
  t.secrets = [
    { name: 'ENCRYPTION_PASSPHRASE', value: passphrase.chomp }
  ]
  t.environments = [
    { name: 'release', reviewers: [{ team: 'maintainers' }] }
  ]
end
# rubocop:enable Metrics/BlockLength

namespace :slack do
  RakeSlack.define_notification_tasks do |t|
    t.bot_token = ENV.fetch('SLACK_BOT_TOKEN', nil)
    t.routing_rules = [
      { when: { type: 'on_hold' },
        channel: 'C038EDCRSQJ', format: :on_hold },  # release
      { when: { actor: 'dependabot[bot]', outcome: 'success' },
        channel: 'C03N711HVDG', format: :success },  # builds-dependabot
      { when: { actor: 'dependabot[bot]' },
        channel: 'C03N711HVDG', format: :failure },  # builds-dependabot
      { when: { outcome: 'success' },
        channel: 'C023XUE76GH', format: :success },  # builds
      { when: {},
        channel: 'C023XUE76GH', format: :failure } # builds
    ]
  end
end

namespace :repository do
  desc 'Set the git author for CI'
  task :set_ci_author do
    sh 'git config --global user.name "LogicBlocks CI"'
    sh 'git config --global user.email "ci@logicblocks.io"'
  end

  desc 'Import the CI GPG key and set it as the git signing key'
  task :set_ci_signing_key do
    # Leiningen reads its Clojars credentials and signs tags and artefacts
    # with this key, and unlocking git-crypt does not leave it in the keyring.
    key_path = 'config/secrets/ci/gpg.private'
    sh "gpg --batch --import #{key_path}"

    key_listing = `gpg --batch --show-keys --with-colons #{key_path}`
    fingerprint = key_listing[/^fpr:+([0-9A-F]+):/, 1]
    raise "Could not read a fingerprint from #{key_path}" unless fingerprint

    sh "git config --global user.signingkey #{fingerprint}"
  end
end

namespace :pipeline do
  desc 'Prepare GitHub Actions pipeline'
  task prepare: %i[
    github:secrets:ensure
    github:environments:ensure
  ]
end

RuboCop::RakeTask.new

RakeInfrablocks.define_workflow_tasks

namespace :build do
  namespace :code do
    desc 'Run all checks on the build code and workflows'
    task check: %i[rubocop workflows:lint]

    desc 'Attempt to automatically fix issues with the test code'
    task fix: [:'rubocop:autocorrect_all']
  end
end

namespace :library do
  RakeLeiningen.define_check_tasks(fix: true)

  namespace :test do
    RakeLeiningen.define_test_task(
      name: :unit,
      type: 'unit',
      profile: 'test'
    )
  end

  namespace :publish do
    RakeLeiningen.define_release_task(
      name: :prerelease,
      profile: 'prerelease'
    )

    RakeLeiningen.define_release_task(
      name: :release,
      profile: 'release'
    )
  end
end

namespace :prerelease do
  desc 'Deploy a namespaced pre-release to Clojars ' \
       '(PR CI only; no commit, no tag, no push)'
  task :publish,
       %i[pr_number run_number run_attempt] =>
         %w[leiningen:ensure] do |_, args|
    %i[pr_number run_number run_attempt].each do |name|
      next if args[name].to_s.match?(/\A\d+\z/)

      raise "Task argument must be a number: #{name}"
    end

    version_pattern = /\A(\(defproject \S+ ")([^"]+)(")/
    source = File.read('project.clj')
    base = source[version_pattern, 2]
    raise 'Could not read the version from project.clj' unless base

    version = "#{base}.pr#{args.pr_number}" \
              ".#{args.run_number}.#{args.run_attempt}"
    begin
      File.write('project.clj',
                 source.sub(version_pattern, "\\1#{version}\\3"))
      sh "#{RubyLeiningen.configuration.binary} deploy"
    ensure
      File.write('project.clj', source)
    end
  end
end
