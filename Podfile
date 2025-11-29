# Uncomment the next line to define a global platform for your project
# platform :ios, '9.0'

target 'HelloAlfred' do
  # Comment the next line if you don't want to use dynamic frameworks
  use_frameworks!
  
  pod 'SwiftLint'
  pod 'Alamofire'
  pod 'GoogleSignIn'
  pod 'Firebase/Auth'
  pod 'Firebase/Analytics'
  pod 'SideMenu'
  pod 'IQKeyboardManagerSwift'
  pod 'FLAnimatedImage'
  pod 'SDWebImage'
  pod 'Highcharts'
  pod 'FlagPhoneNumber'


  # Pods for HelloAlfred
  post_install do |installer|
    installer.pods_project.targets.each do |target|
      target.build_configurations.each do |config|
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '13.0'
      end
    end
  end

end
