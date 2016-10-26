This is a dump of information necessary for maintaining POMF and POMF-based mappings. If you're just a regular user, developer, or even a mapping contributor, you probably don't need this - it is just documented in case someone else needs to ever take up leadership of the POMF project, or wants to adapt it to a different environment.

# Using mappings

## Deobfuscating/reobfuscating JARs

Keep in mind that there are two mapping formats built by POMF: Enigma and Tiny.

### Enigma

The Enigma format is primarily used for deobfuscating the Minecraft JAR for development environments, as well as maintaining the mappings themselves.

To deobfuscate the Minecraft JAR with Enigma:

    java -cp <enigma JAR> cuchaz.enigma.CommandMain deobfuscate <input JAR> <output JAR> <Enigma-format mappings>

NOTE: This will not copy over non-class files from the obfuscated JAR (such as assets)!

### tiny-remapper

The Tiny format is primarily used for dealing with mod deobfuscation and reobfuscation. Unlike the Enigma format, it does _not_ provide argument name mappings.

    java -jar <tiny-remapper JAR> <input JAR> <output JAR> <tiny-format mappings> <from>　<to> [classpath JARs...]

tiny-remapper is able to both deobfuscate and reobfuscate the Minecraft JAR, as well as do the same to mod JARs, with full propagation across the classpath. Note that the classpath JARs have to in the _from_ mappings, not the target ones. To find the mapping names (used for _from_ and _to_), check the uncompressed tiny mapping file - the current defaults are "mojang" (Mojang's obfuscated names) and "pomf" (the deobfuscated names for a given version of POMF).

# Maintaining mappings

## Verifying correctness

Two tools currently exist for verifying mapping correctness:

### weave - package access errors

To test for package access errors (fields/methods not accessible in another class when it should be), simply run weave with the parameters "findMappingErrors <obfuscated Minecraft JAR> <mappings for said JAR>".

### tiny-remapper - field/method shadowing errors

While Enigma should prevent this type of errors nowadays, it's still a valid way of checking for this type of error.

Sadly, the only way I'm aware of actually triggering the checks in is by asking tiny-remapper to obfuscate a JAR based on a Minecraft JAR deobfuscated with Enigma - see above.

## Adding intermediaries

Intermediaries are automatically generated names for Mojang's obfuscated fields, which are supposed to stay constant between versions and POMF mapping changes.

The feature has not been finished, but related code exists in Weave - see the CommandIntermediary class.

# Updating mappings

Updating mappings is currently not supported. While Enigma has its own mapping matcher/updater, it is deeply flawed and only good for matching classes. A new one has to be written.