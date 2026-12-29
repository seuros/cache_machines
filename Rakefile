# frozen_string_literal: true

require 'rb_sys/extensiontask'
require 'rubygems/package'
require 'shellwords'

GEMSPEC = Gem::Specification.load('cache_machines.gemspec')

SUPPORTED_NATIVE_PLATFORMS = %w[
  arm64-darwin
  x86_64-darwin
  aarch64-linux
  x86_64-linux
  x86_64-linux-musl
].freeze

native_ext = RbSys::ExtensionTask.new('cache_machines_native', GEMSPEC) do |extension|
  extension.lib_dir = 'lib/cache_machines_native'
  extension.tmp_dir = 'tmp/rb_sys'
  extension.cross_platform = SUPPORTED_NATIVE_PLATFORMS if ENV.key?('RUBY_TARGET')
end

# A single-version cross build stages its binary at the host binary's path,
# which the gem package depends on, so packaging would also compile for the
# host and fail where the host linker can't target the platform.
if ENV.key?('RUBY_TARGET')
  host_binary = "#{native_ext.lib_dir}/#{native_ext.name}.#{RbConfig::CONFIG['DLEXT']}"
  Rake::Task[host_binary].clear_prerequisites if Rake::Task.task_defined?(host_binary)
end

desc 'Run the Ruby tests with padded_cell'
task :ruby_test do
  files = ENV.fetch('TEST', '').split(',')
  sh 'padded_cell', *files, *Shellwords.split(ENV.fetch('TESTOPTS', ''))
end

desc 'Compile the native extension and test Ruby boundaries'
task test: %i[compile ruby_test]

desc 'Validate Ruby type signatures'
task :rbs do
  sh 'rbs', '-I', 'sig', 'validate'
end

desc 'Build a local source gem (no release or publication tasks)'
task :build do
  mkdir_p 'pkg'
  Gem::Package.build(GEMSPEC, false, false, "pkg/cache_machines-#{GEMSPEC.version}.gem")
end

desc 'Test the Rust-only default workspace member'
task :cargo do
  sh 'cargo', 'test'
end

task default: %i[test cargo rbs]

Dir[File.join(__dir__, 'tasks/*.rake')].sort.each { |f| load f }
