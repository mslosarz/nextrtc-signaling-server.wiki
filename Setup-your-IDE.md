## Why should I change something in my IDE?

In nextRTC signaling server I used lombok [Lombok Project Site](https://projectlombok.org/) lombok provides really nice annotation (like @Getter, @Setter, @Data, etc.) which in process of compilation are replaced with boilerplate code (that's the reason why build in maven works fine without any changes). But your IDE probably will not understand what this annotation means and show compilation error during build.

## Eclipse
Instruction how to configure eclipse with lombok is provided at lombok project page

## IntelliJ
In intelliJ there's a plugin for lombok project