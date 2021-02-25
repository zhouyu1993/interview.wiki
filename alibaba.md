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
// function sort (arr) {
//   let result = []
//
//   let i = 0
//
//   function recursion (id) {
//     i ++
//
//     if (!arr.length) return
//
//     if (id) {
//       const before = arr.findIndex(v => v.before === id)
//
//       if (before > -1) {
//         const item = arr[before]
//
//         result.splice(result.findIndex(v => v.id === id), 0, item)
//
//         arr.splice(before, 1)
//
//         recursion(item.id)
//       }
//
//       const after = arr.findIndex(v => v.after === id)
//
//       if (after > -1) {
//         const item = arr[after]
//
//         result.splice(result.findIndex(v => v.id === id) + 1, 0, item)
//
//         arr.splice(after, 1)
//
//         recursion(item.id)
//       }
//     } else {
//       const first = arr.findIndex(v => v.first)
//
//       if (first > -1) {
//         const item = arr[first]
//
//         result.unshift(item)
//
//         arr.splice(first, 1)
//
//         recursion(item.id)
//       }
//
//       const last = arr.findIndex(v => v.last)
//
//       if (last > -1) {
//         const item = arr[last]
//
//         result.push(item)
//
//         arr.splice(last, 1)
//
//         recursion(item.id)
//       }
//     }
//   }
//
//   recursion()
//
//   console.log(i)
//
//   result = result.map(item => item.id)
//
//   console.log(result)
//
//   return result
// }

function sort (arr) {
  let result = []

  let i = 0

  function recursion (id) {
    arr.forEach((item, index) => {
      i ++

      if (id) {
        if (item.before === id) {
            result.splice(result.findIndex(v => v.id === id), 0, item)

            delete arr[index]

            recursion(item.id)
        }

        if (item.after === id) {
            result.splice(result.findIndex(v => v.id === id) + 1, 0, item)

            delete arr[index]

            recursion(item.id)
        }
      } else {
        if (item.first) {
            result.unshift(item)

            delete arr[index]

            recursion(item.id)
        }

        if (item.last) {
            result.push(item)

            delete arr[index]

            recursion(item.id)
        }
      }
    })
  }

  recursion()

  console.log(i)

  result = result.map(item => item.id)

  console.log(result)

  return result
}

sort([
  { id: 1, before: 2 },
  { id: 2, before: 3 },
  { id: 3, before: 6 },
  { id: 7, before: 5 },
  { id: 8, after: 6 },
  { id: 5, first: true },
  { id: 6, last: true },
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
 * @param {boolean} immediate 设置为 ture 时，是否立即调用函数
 * @returns {Function}
 */
function debounce (callback, duration, immediate) {
  let timer, context, args

  // 延迟执行函数
  const later = () => setTimeout(() => {
    // 延迟函数执行完毕，清空缓存的定时器序号
    timer = null
    // 延迟执行的情况下，函数会在延迟函数中执行
    // 使用到之前缓存的参数和上下文
    if (!immediate) {
      callback.apply(context, args)
      context = args = null
    }
  }, duration)

  // 将返回的匿名函数赋值给 debounced，以便在其上添加取消方法
  const debounced = function (...params) {
    if (!timer) {
      // 如果没有创建延迟执行函数（later），就创建一个
      timer = later()
      // 如果是立即执行，调用函数
      // 否则缓存参数和调用上下文
      if (immediate) {
        callback.apply(this, params)
      } else {
        context = this
        args = params
      }
    } else {
      // 如果已有延迟执行函数（later），调用的时候清除原来的并重新设定一个
      // 这样做延迟函数会重新计时
      clearTimeout(timer)
      timer = later()
    }
  }

  // 添加取消方法
  debounced.cancel = function () {
    clearTimeout(timer)
    timer = null
  }

  return debounced
}
```
