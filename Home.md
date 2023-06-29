Welcome to the CS350_Summer23_Project wiki!
@startuml

title WebsiteAnalysis System

class WebsiteAnalysis {
  +main(args: String[])
}

class Site {
  -path: String
  +getPages(): List<Page>
}

class Page {
  -path: String
  -links: List<Link>
  -images: List<Image>
  -scripts: List<Script>
  -css: List<CSS>
}

class Link {
  -href: String
  -type: String
}

class Image {
  -src: String
  -size: Long
}

class Script {
  -src: String
}

class CSS {
  -href: String
}

WebsiteAnalysis *-- Site
Site *-- Page
Page *-- Link
Page *-- Image
Page *-- Script
Page *-- CSS

@enduml