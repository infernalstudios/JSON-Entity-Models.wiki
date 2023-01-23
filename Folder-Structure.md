JEMs uses a strict folder structure for its Resource Packs. If your pack does not adhere to this structure, it will not work as intended. The following sections will detail each of the structures for Models, Textures, and Animations.

If you don't want to read all of this, you can [scroll down](#example) to see an example.

# Models

All models _must_ be located in the `assets/jsonentitymodels/geo/<modid>` directory. From there, the folder system is as follows:

```
.../<entityName>/(adult|baby)/...
```

The \<modid\> is the mod that this entity comes from. In the case of Vanilla mobs, this is simply "minecraft." The \<entityName\> should be the name of the entity in registry. Typically, this is given by the name of the mob in all lowercase with any spaces replaced by underscores (i.e. "creeper," "iron_golem," etc.). (adult|baby) indicates that both the `<entityName>/baby` and `<entityName>/adult` directories can exist. All mobs require at least one adult model in the adult directory if you include the entity folder. It is not necessary to include a file or folder for baby models. If no baby models are supplied, an adult model will be used on the baby mob, but sized down by 50%. Any subdirectories beyond the adult/baby directory are at your own discretion. If you make a folder for an entity, there must be a model in it or the mod will crash. To not include any changes to a mob, simply do not include a folder for it.

# Textures

Similar to Vanilla Resource Packs, textures must be located in the `assets/jsonentitymodels/textures/entity/<modid>` directory. From there, the folder system is as follows:

```
.../<entityName>/(adult|baby)/<modelName>/...
```

The \<modelName\> must **_exactly_** match the name of the model file this texture is for, excluding the `.geo.json` ending. Any subdirectories below the defined structure can be used at your own discretion. All models must have at least one texture, or the mod will crash.

# Animations

The animation folder structure is very similar to the structure for textures. Animations must be located in the `assets/jsonentitymodels/animations/<modid>` directory. From there, the folder system is as follows:

```
.../<entityName>/(adult|baby)/<modelName>/...
```

As before, the \<modelName\> must exactly match that of the model file which this animation file is to apply to. Again, any subdirectories are at your discretion. All models must have at least one animation file, or the mod will crash.

# Variants

Adding variants is as simple as adding additional files. If you have more than one model file in any entity's adult or baby folder, those additional models will be used as alternative variants. Since textures and animations are model dependent, texture and animation variants are created by placing additional files in the corresponding model folder within the texture or animation directory. The system will handle the rest!

# Example

<details>
  <summary><code>assets/jsonentitymodels</code></summary>
  <ul>
    <li>
      <details>
        <summary><code>geo/&lt;modid&gt;/&lt;entityname&gt;</code></summary>
        <ul>
          <li>
            <details>
              <summary><code>adult</code></summary>
              <ul>
                <li><code>model1.geo.json</code></li>
                <li><code>model2.geo.json</code></li>
              </ul>
            </details>
          </li>
          <li>
            <details>
              <summary><code>baby</code></summary>
              <ul>
                <li><code>model3.geo.json</code></li>
                <li><code>model4.geo.json</code></li>
              </ul>
            </details>
          </li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>
          <code>textures/entity/&lt;modid&gt;/&lt;entityname&gt;</code>
        </summary>
        <ul>
          <li>
            <details>
              <summary><code>adult</code></summary>
              <ul>
                <li>
                  <details>
                    <summary><code>&lt;model1name&gt;</code></summary>
                    <ul>
                      <li><code>texture1.png</code></li>
                      <li><code>texture2.png</code></li>
                    </ul>
                  </details>
                </li>
                <li>
                  <details>
                    <summary><code>&lt;model2name&gt;</code></summary>
                    <ul>
                      <li><code>texture3.png</code></li>
                    </ul>
                  </details>
                </li>
              </ul>
            </details>
          </li>
          <li>
            <details>
              <summary><code>baby</code></summary>
              <ul>
                <li>
                  <details>
                    <summary><code>&lt;model3name&gt;</code></summary>
                    <ul>
                      <li><code>texture4.png</code></li>
                      <li><code>texture5.png</code></li>
                    </ul>
                  </details>
                </li>
                <li>
                  <details>
                    <summary><code>&lt;model4name&gt;</code></summary>
                    <ul>
                      <li><code>texture6.png</code></li>
                    </ul>
                  </details>
                </li>
              </ul>
            </details>
          </li>
        </ul>
      </details>
    </li>
    <li>
      <details>
        <summary>
          <code>animations/&lt;modid&gt;/&lt;entityname&gt;</code>
        </summary>
        <ul>
          <li>
            <details>
              <summary><code>adult</code></summary>
              <ul>
                <li>
                  <details>
                    <summary><code>&lt;model1name&gt;</code></summary>
                    <ul>
                      <li><code>animation1.json</code></li>
                      <li><code>animation2.json</code></li>
                    </ul>
                  </details>
                </li>
                <li>
                  <details>
                    <summary><code>&lt;model2name&gt;</code></summary>
                    <ul>
                      <li><code>animation3.json</code></li>
                    </ul>
                  </details>
                </li>
              </ul>
            </details>
          </li>
          <li>
            <details>
              <summary><code>baby</code></summary>
              <ul>
                <li>
                  <details>
                    <summary><code>&lt;model3name&gt;</code></summary>
                    <ul>
                      <li><code>animation4.json</code></li>
                      <li><code>animation5.json</code></li>
                    </ul>
                  </details>
                </li>
                <li>
                  <details>
                    <summary><code>&lt;model4name&gt;</code></summary>
                    <ul>
                      <li><code>animation6.json</code></li>
                    </ul>
                  </details>
                </li>
              </ul>
            </details>
          </li>
        </ul>
      </details>
    </li>
  </ul>
</details>