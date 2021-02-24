```js
/**
 * 排序后输出 id
 * before 2，意思是排在 id 2 的前面，first 意思是排最前面
 * @param {Array<Object>} list
 * @returns {Array<number>}
 * @example
 * [
 *  { id: 1, before: 2 },
 *  { id: 2, before: 3 },
 *  { id: 3, before: 6 },
 *  { id: 5, first: true },
 *  { id: 6, last: true },
 *  { id: 7, before: 5 },
 *  { id: 8, after: 6 },
 * ];
 * 输出为
 * [7, 5, 1, 2, 3, 6, 8];
 */
function sort (arr) {
  let result = []

  function recursion (arr) {
    if (arr.length) {
      const item = arr[0]

      arr.splice(0, 1)

      if (item.first) {
        result.unshift(item)
      } else if (item.last) {
        result.push(item)
      } else if (item.before) {
        const index = result.findIndex(v => v.id == item.before)

        if (index > -1) {
          result.splice(index, 0, item)
        } else {
          const index = arr.findIndex(v => v.id == item.before)

          result.push(item, arr[index])

          arr.splice(index, 1)
        }
      } else if (item.after) {
        const index = result.findIndex(v => v.id == item.after)

        if (index > -1) {
          result.splice(index + 1, 0, item)
        } else {
          const index = arr.findIndex(v => v.id == item.after)

          result.push(arr[index], item)

          arr.splice(index, 1)
        }
      }

      return recursion(arr)
    }
  }

  recursion(arr)

  // console.log(result)

  result = result.map(item => item.id)

  console.log(result)

  return result
}

sort([
  { id: 1, before: 2 },
  { id: 2, before: 3 },
  { id: 3, before: 6 },
  { id: 5, first: true },
  { id: 6, last: true },
  { id: 7, before: 5 },
  { id: 8, after: 6 },
])

/**
 * 排序后输出 id
 * before 2，意思是排在 id 2 的前面，first 意思是排最前面
 * @param {Array<Object>} list
 * @returns {Array<number>}
 * @example
 * [
 *  { id: 1, before: 2 },
 *  { id: 2, before: 3 },
 *  { id: 3, before: 6 },
 *  { id: 5, first: true },
 *  { id: 6, last: true },
 *  { id: 7, before: 5 },
 *  { id: 8, after: 6 },
 * ];
 * 输出为
 * [7, 5, 1, 2, 3, 6, 8];
 */
function sort (arr) {
  let result = []

  const len = arr.length

  for (let i = 0; i < len; i ++) {
    const item = arr[i]

    if (result.findIndex(v => v.id == item.id) === -1) {
      if (item.first) {
        result.unshift(item)
      } else if (item.last) {
        result.push(item)
      } else if (item.before) {
        const index = result.findIndex(v => v.id == item.before)

        if (index > -1) {
          result.splice(index, 0, item)
        } else {
          result.push(item, arr.find(v => v.id == item.before))
        }
      } else if (item.after) {
        const index = result.findIndex(v => v.id == item.after)

        if (index > -1) {
          result.splice(index + 1, 0, item)
        } else {
          result.push(arr.find(v => v.id == item.before), item)
        }
      }
    }
  }

  // console.log(result)

  result = result.map(item => item.id)

  console.log(result)

  return result
}

sort([
  { id: 1, before: 2 },
  { id: 2, before: 3 },
  { id: 3, before: 6 },
  { id: 5, first: true },
  { id: 6, last: true },
  { id: 7, before: 5 },
  { id: 8, after: 6 },
])

/**
 * 将数组转换成树状结构
 * @param {Array} arr
 * @returns {Object}
 * @example
 * [
 *   { id: 1, name: 'i1' },
 *   { id: 2, name: 'i2', parentId: 1 },
 *   { id: 4, name: 'i4', parentId: 3 },
 *   { id: 3, name: 'i3', parentId: 2 },
 *   { id: 5, name: 'i5', parentId: 4 },
 * ]
 * 转换后
 * {
 *   id: 1,
 *   name: 'i1',
 *   children: [
 *     { id: 2, name: 'i2', parentId: 1, children: [...] },
 *   ]
 * }
 */
function convert2Tree (arr) {
  const result = []

  const map = {}
  arr.forEach(item => {
    map[item.id] = item
  })

  // console.log(map)

  arr.forEach(item => {
    const parent = map[item.parentId]

    if (parent) {
      (parent.children || (parent.children = [])).push(item)
    } else {
      result.push(item)
    }
  })

  console.log(JSON.stringify(result))

  return result
}

convert2Tree([
  { id: 1, name: 'i1' },
  { id: 2, name: 'i2', parentId: 1 },
  { id: 4, name: 'i4', parentId: 3 },
  { id: 3, name: 'i3', parentId: 2 },
  { id: 5, name: 'i5', parentId: 4 },
])

/**
 * 实现 debounce
 * @param {Function} callback
 * @param {number} duration
 * @returns {Function}
 */

function debounce (callback, duration) {
  let timer = 0

  return function (...args) {
    if (timer) clearTimeout(timer)

    timer = setTimeout(() => {
      callback.apply(this, args)
    }, duration)
  }
}
```
